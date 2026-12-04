---
# Documentation: https://sourcethemes.com/academic/docs/managing-content/

title: "Blast Radius by Design: Service Bundles, ABAC and Supply-Chain Security"
subtitle: "Team roles or per-repo roles? Neither. Bundle the service, enforce with attributes, and let owners run the inside."
summary: "How to contain a supply-chain compromise to one service without a role per repo: bundle each service into a logical container, deploy immutable dependency snapshots, and enforce isolation with attributes. Ownership is distributed to the teams that know the service, and the centre owns only the rules of the road."
authors: [rohit]
tags: [abac,supply-chain-security,cicd,iam,sso,platform-engineering,zero-trust]
categories: [Security]
date: 2026-12-03T00:00:00+00:00
lastmod: 2026-12-03T00:00:00+00:00
featured: false
draft: false

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: "Teams access a service bundle by attribute"
  focal_point: "smart"
  preview_only: false

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects: []

---

I recently came across this question in a security community:

> *As a security engineer, if you had to choose between team-based roles and dedicated per-repo roles for IaC deployment pipelines, which would you pick and why? Obviously, a lot depends on company culture and how things are currently set up.*
>
> *Personally, I prefer dedicated roles because they keep the blast radius small in a supply chain attack or compromise. Team-based roles are better than standing admin privileges, sure, but the shared blast radius is still pretty high. The flip side is scale, when a company has thousands of repos, managing a dedicated role for every single one creates real operational overhead. How are you all handling this trade-off?*

The instinct in that question is right, and it's a trade-off I know well. I worked at a large tech organisation, big enough that this was an everyday problem, not a whiteboard debate. They solved it, and the answer was neither option.

The moment it clicked for me was a routine one. I needed to review a service, which meant read-only access to its git repo, its cloud accounts and the rest. I went looking for the admin who could grant it, assuming the access would come from a central team. It didn't. The team that owned the service granted it themselves, across all of it, and once my review was done they revoked it just as smoothly.

That small moment is why I'm writing this down. Access was decided by the people who understood the service, not by a queue in front of a central team.

## The short answer

The approach where I worked was an **ABAC + resource-bundling** model. Instead of scoping roles to a whole team or a single repo, the organisation bundled everything one service needs (app repos, infrastructure-as-code repo, secrets, cloud accounts and deployment targets) into one logical container. I'll call it a **service bundle**. A microservice that spans three repos shares one bundle. A team with ten unrelated services gets ten. Where I worked, each bundle had its own cloud account. A shared account can work too, with labels doing the separation, but I'll describe what I saw.

Permissions are enforced dynamically through attributes such as `bundle_id` and `owner_team`. If Service A in Bundle A is compromised, it can reach only what's inside Bundle A, not even other services its team owns. Day-to-day access inside a bundle belongs to the owning team. Central security enforces only a few automated guardrails at the edge, such as keeping personal bundles out of production.

None of this depends on a particular cloud or vendor. It needs four generic ingredients: an identity provider that carries attributes, labels on resources, federated identity for CI/CD pipelines, and an organisation-level policy layer.

## Why both options hurt

**Team-based roles** draw the boundary around *people*. Everything the team owns sits behind one role, so a compromised dependency in the least important internal tool can reach the payments database.

**Per-repo roles** draw it around *code*. The blast radius is small, but role count grows with repo count. At a couple of thousand repos, nobody reviews the trust policies, they drift into near-copies with slightly different wildcards, and a repo usually isn't the real unit anyway. A service is often an app repo, a worker repo and an infrastructure repo that all need the same access.

Both options share a deeper problem: **somebody central has to manage them.** Team roles need a platform team to carve them up. Per-repo roles need a ticket for every new repo. The workload of the centre, meaning the platform and central security teams, grows with the organisation, and the centre becomes the bottleneck.

![Three ways to draw the boundary: one role per team, one role per repo, one logical container per service](diagram-options.png)

The unit that matters is the **service**, and the people who understand a service best are the team that owns it. That points to a different operating model, which I'll come back to after the mechanics.

## The service bundle

![A service bundle: attributes, repos, pipelines, secrets and cloud resources inside one logical container](diagram-bundle.png)

Four rules make it work:

1. **One service, one bundle.** Don't group by team.
2. **Everything inside inherits the bundle's identity.** Resources carry the bundle's attributes, and pipelines run as the bundle. Nothing is configured resource by resource.
3. **Open inside, closed across.** Resources inside a bundle can reach each other. Access across bundles is denied by default, and opens only for the bundles listed as `consumers` in the manifest.
4. **Owners run the inside; the centre governs the edge.** The owning team manages access within the bundle. Central security owns a small set of guardrails at the edge.

A bundle is described once, in a manifest that lives with the owning team. The registry records every manifest and is the inventory of every bundle:

```yaml
bundle_id: checkout-auth
bundle_type: team                # team | personal
owner_team: payments             # maps to the identity-provider attribute team=payments
compliance_class: pci            # required for prod; triggers extra guardrails
repositories:
  - org/checkout-api
  - org/checkout-worker
  - org/checkout-infra
depends_on:                      # resolved into every snapshot (see below)
  - bundle: payments-gateway
    artifact: gateway-client
    range: "^1.4"
consumers:                       # bundles allowed to call this one's runtime APIs
  - bundle: shopping-cart
```

## ABAC: one policy instead of thousands

A bundle is only a logical container until something enforces it. If roles enforce it, you've rebuilt Option B under a new name. **Attribute-based access control (ABAC)** enforces it instead, by comparing attributes on the caller with attributes on the resource.

| Attribute | Lives on | Set by | Used for |
|---|---|---|---|
| `team` | A person's session | Identity provider | Day-to-day access to their team's bundles |
| `bundle_id` | A pipeline's session **and** every resource | Pipeline identity (see below) / provisioning templates | Single-bundle isolation |
| `bundle_type` (`team` or `personal`) | Pipeline session and resources | Registry | Keeping personal bundles out of production |
| `owner_team` | Resources | Provisioning templates | Linking resources to people |
| `compliance_class` | Resources | Registry | Extra rules for regulated services |
| `snapshot_id` | Pipeline session | Pipeline identity (see below) | Audit: which release made this change? |

*You may act on a resource only if you belong to its bundle.* Going from 50 bundles to 5,000 adds manifests. It doesn't add policies.

**One check, two questions.** Every request goes through a separate authorization service, which I'll call `bundle-checker`. First it checks scope: does the caller belong to the resource's bundle? A caller can qualify in different ways. A pipeline qualifies through its `bundle_id`, an engineer through a `team` that matches the bundle's `owner_team`, and anyone else through an explicit grant from the owning team. That decides *which resources* the caller can reach. Then it checks the resource's Unix-style `rwx` permissions to decide *which actions* the caller can take on it. That's how a security reviewer gets read-only access to a repo while the developers on the same repo have write. It's also how I got access for my review: the owning team granted me read, and nothing more. Keep the action lists tight: a deployer can update a service, but it has no business editing access policies.

![bundle-checker validates every request: the caller's bundle must match the resource's, then the action must be allowed by the resource's read and write permissions](diagram-layers.png)

Two cautions:

- **Attribute-condition support varies by platform and by resource type.** Resources that can't be conditioned on attributes need another control.
- **Unlabelled means unowned.** An unlabelled resource should match nobody. Track label coverage as a metric.

## Identity: people and pipelines

The principle is that **entitlements are derived, not granted.** Attributes arrive with a person's login or a pipeline's token, and a few shared policies compare them against resource attributes.

**People.** Engineers sign in through single sign-on, and attributes such as `team` ride along on the session. Team membership alone would recreate Option A for people, with one engineer reaching every bundle their team owns. Two things narrow it: `bundle-checker`'s `rwx` permissions decide what each person can do on each resource, and changes reach production through each bundle's pipeline rather than by hand.

When someone changes teams, their directory group changes and the next session carries the new `team`. No ticket revokes the old access or grants the new. This also stops authorisation creep. Every grant tied to the old team stops matching, so access doesn't quietly pile up across moves, and nobody has to remember what to unwind.

Grants to individuals sit outside that. My read-only review access was one, and the owning team revoked it themselves when the review ended. An expiry on individual grants makes that automatic, so revocation doesn't depend on someone remembering. Production sessions should also be short-lived, with a way to revoke older ones, because an issued session stays valid until it expires. Without that, "instant offboarding" is just a slogan.

**Pipelines.** The isolation rule is simple: a pipeline can act only on resources in its own bundle. The subtle part is where the pipeline's `bundle_id` comes from, because a pipeline must never be able to vouch for itself. The obvious approach puts a `bundle_id` claim in the CI identity token and lets the cloud trust it. But if the repo or workflow file can assert its own bundle, a compromised repo can claim to be any bundle. The fix is a small **token broker** between CI and the cloud:

![Token broker: the CI identity is checked against the registry and signing rules, then short-lived credentials carrying the bundle attributes are issued](diagram-broker.png)

The attributes are decided by the **registry**, never by the caller. The rule that each repo maps to exactly one bundle is what the broker trusts. Putting `snapshot_id` in the session (snapshots are covered in the supply-chain section below) means every API call in your audit logs carries the snapshot that made it, so "what deployed this?" has a direct answer.

That makes the registry and the token broker the most sensitive systems in the design. Whoever can change them can move a repo into another bundle or mint any bundle's credentials. Where I worked, they were treated as super-admin systems, and only a small set of people had access to them.

If you can't build a broker yet, generate one role or machine identity per bundle from the registry, all from one template, and make each one trust only that bundle's repos. You still get an identity per bundle, a machine writes it instead of a person, and a compromised repo can't borrow another bundle's identity.

## Distributed by design

The attributes and permissions are the mechanism. The point is the **operating model**: management is distributed, not centralised. The centre sets a few rules that hold everywhere, and the owning teams make every other decision.

| Decision | Who makes it |
|---|---|
| What services exist, and which bundle each belongs to | **Owning team** |
| Who gets which permissions inside the bundle, including outside reviewers | **Owning team** |
| When to take a dependency update or ship a release | **Owning team** |
| Which other bundles may call this one (the `consumers` list) | **Owning team** |
| The attribute vocabulary, manifest schema, registry and templates | Platform team |
| The guardrails every bundle must satisfy | Central security |
| Quarterly review of each bundle's permissions and policies | Audit team |

Four practices make this work:

- **Self-service creation.** Teams create their own bundles. Nobody files a ticket with a central team to get one, and the automated guardrails are what a new bundle has to pass.
- **Policy as code.** The centre writes checks, such as "every repo belongs to exactly one bundle" and "production bundles must declare a compliance class", and a machine applies them to every manifest. People review the rules, and the machine checks every manifest against them.
- **Visibility without control.** The registry gives the centre a complete inventory of what exists, who owns it and what depends on what. It sees everything and manages almost nothing.
- **Quarterly audit.** Every quarter, the audit team reviews the permissions and policies of each bundle. Distributed ownership still needs an independent check, and this is that check on a fixed cycle.

Central rule-writing scales with the number of **rules**, which stays roughly constant, not with the number of **services**, which keeps growing. The quarterly audit is the one central task that touches every bundle, and it's a scheduled review, not a ticket queue in front of every change.

## The supply-chain half: deploy snapshots, not branches

Bundles answer *what can this code touch?* They don't answer *what code is this, exactly?* For that, the organisation used an idea I think is under-appreciated: the **dependency snapshot**. It's an immutable, fully resolved record of everything a service is built from: its own source revision, every third-party package (direct and transitive) at an exact version, base images by digest, build tooling, and the published artifacts of **other bundles** it depends on.

A snapshot never changes. **Any change to any input creates a new snapshot.** It isn't "the lockfile, updated". It's a new, numbered, permanent object, and that object is the unit your pipeline deploys.

None of the parts are new. A snapshot brings together lockfiles for each package ecosystem, container images pinned by digest, a software bill of materials (SBOM) listing every component, and build provenance that records how the artifact was produced, as described by [SLSA](https://slsa.dev). What's new is treating that whole set as one registered, immutable release.

When a bundle depends on another bundle's service, that dependency is pinned in the snapshot like any other package. Changes ripple, but only as new snapshots, each going through its own pipeline:

![Ripple: one upstream release creates new snapshots in downstream bundles, each through its own pipeline](diagram-ripple.png)

Two things follow:

- **Upstream releases never silently change your production.** Your running snapshot still says `1.4.1` until a new snapshot with `1.4.2` goes through your pipeline. Dependencies move as published artifacts, so no bundle needs credentials into another's.
- **Impact analysis becomes a query.** The day a critical library vulnerability is announced, "which production services contain it, at which version, and who owns them?" becomes a registry query instead of a scramble. Rollback means redeploying the previous snapshot, which already passed the pipeline.

Two more controls sit on top of snapshots. The first is a promotion gate. A new snapshot is always created, but it reaches production only after tests, a policy or human approval, and a cooldown for brand-new third-party releases. Many public package ecosystems pull malicious releases shortly after they're found, so a short wait buys detection time. Security patches use the same pipeline with a shorter gate and no bypass.

The second is raising privilege stage by stage, according to how much you trust the code running:

![Pipeline: build and test get no cloud credentials, attest holds the signing key, staging and prod get scoped deploy credentials](diagram-pipeline.png)

Installing and testing third-party packages is where a malicious dependency would execute, so those stages get no cloud or deploy credentials. They get only what they need to run: read access to the package and image registries they pull from. The attest stage records the build's provenance and signs it, with tools such as [Sigstore](https://www.sigstore.dev) or [in-toto](https://in-toto.io). Stages that do have credentials handle only output whose signature and provenance have been verified.

## Guardrails: the rules owners can't override

Owners are free inside their bundle. A few organisation-level deny policies sit above that and can't be changed from inside it. They're the only part the centre enforces directly. One example shows the idea.

Any employee can create a **personal bundle** for themselves, to experiment, learn or prototype. Whatever its owner configures, nothing in a personal bundle may deploy to production:

```plaintext
DENY  any action in production
  WHEN caller is a pipeline AND caller.bundle_type != "team"
```

The rule says "not `team`" rather than "is `personal`", so a pipeline with a missing or misspelled attribute is blocked instead of slipping through. **Allow-list the value you want, and don't deny-list the value you fear.** It also targets *pipelines*, not every caller. Human sessions carry `team` rather than `bundle_type`, and a rule written too broadly would lock out the engineers who need to read production.

## What a compromise looks like

Suppose `gateway-client 1.4.2` turns out to be malicious.

- **At build time,** it ran without cloud or deploy credentials. It could read from the package registries, but it couldn't change anything outside the build.
- **At runtime,** it runs as the `checkout-auth` service. It can read that bundle's own secrets, and that's the residual risk. It can't read `refunds`, reach another bundle's data, relabel itself into another bundle, or carry a personal bundle's credentials into production.
- **For the response,** a registry query lists every other snapshot containing `gateway-client 1.4.2` within minutes. Audit logs show what each snapshot touched. The owning teams roll back by redeploying the previous snapshot, without waiting for the centre.

It can still hurt one service. The difference is that you lose one service rather than everything the team owns, and you can find the rest quickly.

## Why this still matters

The attacks this model limits keep making the news:

- **Build systems are targets.** In the SolarWinds compromise (2020), attackers broke into the vendor's build process and shipped a backdoor inside a signed product update. Signing didn't help, because the malicious code was signed too. The product also ran with broad access inside customer networks, so the backdoor inherited that reach. Both halves matter: protect the build, and limit what any one service can touch.
- **One library can hide everywhere.** The xz-utils backdoor ([CVE-2024-3094](https://nvd.nist.gov/vuln/detail/CVE-2024-3094)) was planted in a widely used compression library and caught by chance before it reached most stable Linux distributions. Every team's first question was "are we running it, and where?" With snapshots, that's a query.
- **CI jobs run other people's code next to your secrets.** In March 2025 the widely used CI action `tj-actions/changed-files` was compromised ([CVE-2025-30066](https://nvd.nist.gov/vuln/detail/CVE-2025-30066)). Its version tags were repointed to malicious code that printed CI secrets into build logs. Pinning to an immutable version would have avoided the swap, and per-bundle credentials would have capped what a leaked secret could reach.

None of these is fixed by choosing a role model. Each is smaller when credentials are scoped to one service and every deploy is a known, immutable set of inputs. None of it needs a large company's internal tooling either. Scoped identities, pinned dependencies and a record of who owns what are things a team can start on at any size.

## Back to the question

Team roles or per-repo roles? Neither. Put everything a **service** needs into one logical container and describe it once in a manifest. Enforce it with **attributes** from sources the caller can't forge, and with per-resource permissions on top. Deploy **snapshots**, so you know what's running and can find every affected service when something goes wrong. Let **owners run everything inside** their bundle, keep the centre to a few guardrails nobody inside can undo, and audit each bundle on a fixed cycle.

You get the blast radius of per-repo roles and the operating cost of team roles. The centre stops being a bottleneck because it writes and enforces a handful of rules, instead of hand-managing access for thousands of services.

The thing that stayed with me is that security scaled by setting a few shared rules and letting every owning team operate freely within them, rather than putting people and process in front of every change. If you're facing the same trade-off, start there: not "which role model?", but "who should be making each of these decisions?"

I'd like to hear how you're handling it. If you've found a different answer to the original question, I'm interested.
