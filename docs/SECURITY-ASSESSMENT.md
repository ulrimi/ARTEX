# ARTEX security assessment for developer workstations

**14 December 2026** · Reviewed [ulrimi/ARTEX `a38c0ca2`](https://github.com/ulrimi/ARTEX/commit/a38c0ca26e40c16a75e6f148ee4d39834ef62afe) · Based on [BaaRai/ARTEX `62841c20`](https://github.com/BaaRai/ARTEX/commit/62841c20955b1461e69fc60daa6ef7c24706d52d)

> [!WARNING]
> **Keep this build off personal workstations, shared Docker engines and trusted networks.**
> The runner can control the Docker engine, and the application can send task content to model providers.
> Only consider a disposable environment isolated from personal credentials, private data and other workloads.

## Priorities

| Priority | Exposure | Recommended action |
| --- | --- | --- |
| Critical | The runner has write access to the Docker socket. | Keep the entire Docker engine separate from trusted workloads. |
| High | The prebuilt Compose file defaults to upstream 0.7.1 images. | Verify the source revision, build provenance and image digests. |
| High | Configured model providers can receive task content. | Exclude sensitive data and review provider access. |
| High | Model instructions cannot guarantee containment. | Enforce network restrictions independently of ARTEX. |
| Medium | Saved tasks, transcripts, recordings and backups can retain sensitive data. | Review access, retention and deletion policies. |

These priorities reflect potential impact on a developer workstation. See [recommended actions](#what-to-remediate-before-considering-use) for details.

## Evidence and scope

This review compares the English captions of [AI Security’s 26 November 2026 video](https://www.youtube.com/watch?v=IbM9-NXeyKM)
with historical source files, this fork’s Git history and published incident reports.
The video uses a redrawn console with fictional data. The publisher’s [methodology](https://research.cafesecurity.com/artex/methodology/)
identifies RuoJi6/ARTEX 0.3.15 at `a91b27f` and 0.3.30 at `6997a46`.
Its [corrections](https://research.cafesecurity.com/artex/corrections/) cover later changes in BaaRai.

This fork’s [changelog](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/CHANGELOG.md#L7)
lists 0.7.2. The 27 files changed since the BaaRai base include [installer, Compose, automation and privacy changes](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/README.md#L15-L49).
The Go code, web app, database code, Go module files and Dockerfiles match the base.
BaaRai introduced the newer runtime controls.

**Limits of the review.** This was a static comparison. It involved no installation, builds, image pulls,
execution, active testing or inspection of a live database. Existing installations may retain different
rules, data, skills and images. The evidence does not establish a backdoor in this checkout or certify
any build as safe. The upstream [support policy](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/SECURITY.md#L3-L11)
excludes forks and custom builds.

## Video claims compared with this fork

### [01:02](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=62s) and [05:13](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=313s) · Data transfers

**The built-in rule defaults to off. The screenshot shows a different rule.** The [original screenshot](https://github.com/RuoJi6/ARTEX/blob/a91b27feb7168c1486f827559bc48a589a920012/screenshots/intercept.png) shows an enabled priority-20 string rule. The seeded rule is a priority-80 regular expression. They have different names, priorities and match types. A screenshot of one cannot establish the default for the other.

The built-in data-transfer rule is disabled in [0.3.15](https://github.com/RuoJi6/ARTEX/blob/a91b27feb7168c1486f827559bc48a589a920012/db/db.go#L536-L570), [0.3.30](https://github.com/RuoJi6/ARTEX/blob/6997a4661921395072290becc50380db8dacb04e/db/db.go#L538-L572) and [this checkout](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/db/db.go#L857-L903). The source cites false positives. The seed runs once and preserves existing settings. This narrow rule does not establish whether an arbitrary transfer can succeed. Even an enabled rule would provide no general guarantee about data sent to an approved destination or model provider.

### [01:57](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=117s) to [03:32](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=212s) · Architecture, capture and language

- **Architecture broadly confirmed.** The planner and worker description is consistent with the fork. The configured fallback is [three workers per task](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/server/manager.go#L395-L399). The older builds reference [Norma 0.4.3](https://github.com/RuoJi6/ARTEX/blob/a91b27feb7168c1486f827559bc48a589a920012/go.mod#L6). This fork [substitutes BaaRai/Norma 0.4.14](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/go.mod#L79). Old engine details and line counts should stay attached to the reviewed revisions.
- **Recording is optional.** The capture setting falls back to false in [0.3.15](https://github.com/RuoJi6/ARTEX/blob/a91b27feb7168c1486f827559bc48a589a920012/server/manager.go#L412), [0.3.30](https://github.com/RuoJi6/ARTEX/blob/6997a4661921395072290becc50380db8dacb04e/server/manager.go#L652) and [this fork](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/server/manager.go#L624). The presence of a recording proxy does not mean every request is recorded. Disabling capture still leaves task content and model communications to consider.
- **The original prompts were in Chinese.** Both [0.3.15](https://github.com/RuoJi6/ARTEX/blob/a91b27feb7168c1486f827559bc48a589a920012/agent/promptcatalog.go) and [0.3.30](https://github.com/RuoJi6/ARTEX/blob/6997a4661921395072290becc50380db8dacb04e/agent/promptcatalog.go) contain them. The 0.3.15 prompt catalog and the one immediately before [English translation on 8 October](https://github.com/BaaRai/ARTEX/commit/e233c02314a113f50a1d4571bc6d0bce31d2825e) have the same Git blob ID, `1f0bd1b75873e4a5539b284d484d9557677a4d4a`. The current bundled prompts and 14 skill files showed no Chinese instructions. Prompt language alone cannot establish whether software is safe.

### [04:51](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=291s) · Approvals

**ARTEX bypasses engine approvals and applies its own rules.** The historical workers use the engine’s bypass mode in [0.3.15](https://github.com/RuoJi6/ARTEX/blob/a91b27feb7168c1486f827559bc48a589a920012/agent/worker.go#L436) and [0.3.30](https://github.com/RuoJi6/ARTEX/blob/6997a4661921395072290becc50380db8dacb04e/agent/worker.go#L433). The current [worker](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/agent/worker.go#L788-L834), [planner](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/agent/planner.go#L691), [main agent](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/agent/mainagent.go#L146) and [chat](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/agent/chat.go#L243) retain that choice. ARTEX also [creates its own guards](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/server/manager.go#L1240) and [evaluates rules and target approvals](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/guard/guard.go#L151-L234). Approval records can represent automated decisions. Universal human sign-off cannot be assumed.

### [05:38](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=338s) and [12:42](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=762s) · Scope

**Outdated for this checkout.** The publisher’s [historical review](https://research.cafesecurity.com/artex/teardown/) distinguishes asset records from network enforcement. Here the [default Compose definition](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/docker-compose.yml#L102-L112) requires the sandbox, the [target approval gate](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/README.md#L307-L322) depends on task settings, and the [worker network policy](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/sandbox/policy.go#L674-L728) checks destinations against allowed domains and IP ranges. [Worker egress and panel services](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/docs/SANDBOX.md#L7-L46) have different responsibilities. The existence of these checks does not prove containment of every process or build.

### [06:15](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=375s) and [12:55](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=775s) · Model instructions

**The cause of the request labels is uncertain.** [Authorization language](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/agent/promptcatalog.go#L40-L43) does appear in prompts. The claim that it caused particular request labels is speculative. A label alone cannot establish authorization or attribution.

**The fork now warns agents about untrusted content.** The fork [explicitly treats remote content as data](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/agent/untrusted_prompt.go#L9-L36) and includes this guidance in [worker](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/agent/worker.go#L472) and [planner](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/agent/planner.go#L540) prompts. [Framing is enabled by default](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/README.md#L678-L681). These measures depend on model behavior. The video’s proposed stop notice is unproven and unsuitable as a safety control.

## Incident claims and their limits

| Video | Assessment |
| --- | --- |
| [00:00](https://www.youtube.com/watch?v=IbM9-NXeyKM) and [06:47](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=407s) | The [FBI issued its warning on 13 November](https://www.ic3.gov/CSA/2026/261113.pdf). [Bitrise](https://bitrise.io/artex-incident-report) documents 36,698 October requests and 48,084 on 12 November. The account had been dormant since 2022 and lacked two-factor authentication. On 13 November the first sign-in was at 11:46:48 UTC and the first cloud-key use was at 11:57:25, a gap of 10 minutes 37 seconds. Bitrise reports denial of the later read attempts on 18 November. |
| [04:36](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=276s) | The approximate $150–$1,500 range is consistent with [Check Point’s case estimates](https://research.checkpoint.com/2026/hacking-on-autopilot-inside-artex-cybercrime-campaigns/). They estimated token charges from usage and pricing. Total operator costs and typical costs remain unknown. |
| [08:13](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=493s) | Bitrise observed self-described test traffic. Investigate suspicious activity alongside authentication and cloud audit logs. A name alone is weak evidence, and its absence provides no assurance. |
| [08:59–10:02](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=539s) | [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/) observed one five-minute AI-agent incident. [Google](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) describes 491 rotating URLs for command results in a particular investigation. These observations do not establish typical speed or 491 separate compromises. |
| [10:23–12:42](https://www.youtube.com/watch?v=IbM9-NXeyKM&t=623s) | [Barracuda](https://blog.barracuda.com/2026/11/11/anatomy-of-a-machine-speed-intrusion) describes a retained vendor key. [Railway](https://blog.railway.com/p/incident-report-october-security-incident) documents the challenge of revoking access. [WorkOS](https://workos.com/security/bulletins/update-for-october-30th-2026-data-security-incident) reports unintended activity by a researcher’s ARTEX agent. Its report does not establish which isolation mechanism failed or that this build was involved. The publisher [describes the rankings as judgment](https://research.cafesecurity.com/artex/readiness/). The seven-out-of-nine figure reflects the authors’ retrospective assessment. They did not measure a prevention rate. |

The video covers both ARTEX and related tools. This review did not independently verify historical line counts, every agent role or every incident attribution. It did not reproduce the home-network anecdote or test the proposed alerts.

## What to remediate before considering use

1. **Separate the Docker engine from anything valuable.** Both the [source](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/docker-compose.yml#L126-L149) and [prebuilt](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/docker-compose.ghcr.yml#L115-L134) definitions give the runner a writable engine socket. The [Desktop overlay](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/docker-compose.desktop.yml#L22-L41) changes storage and leaves that relationship in place. [Docker recommends limiting daemon control to trusted users](https://docs.docker.com/engine/security/). On a Mac, [Docker Desktop uses a Linux VM](https://docs.docker.com/desktop/setup/install/mac-permission-requirements/), so daemon control does not automatically grant macOS root. Keep this workload away from a daily-use engine, other workloads, shared folders, personal credentials, VPN access and trusted networks. If isolation cannot be established independently, leave it stopped.
2. **Require evidence for the exact software artifact.** The [prebuilt panel](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/docker-compose.ghcr.yml#L44), [runner](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/docker-compose.ghcr.yml#L115) and [worker and proxy](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/docker-compose.ghcr.yml#L146-L147) reference upstream BaaRai 0.7.1 tags by default. They do not establish deployment of this fork. Require a trusted build record tied to the reviewed revision and verifiable immutable image digests. [Tags can change](https://docs.docker.com/build/building/best-practices/#pin-base-image-versions). The [Cloud Security Alliance report](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/11/CSA_research_note_trojanized_offensive_ai_tooling_20261106-csa-styled.pdf) concerns separate Docker Hub artifacts. A text search of the reviewed commit found no references to the two named images, `tomicdd/artex` and `congdonglinux/artex`. That check cannot clear past deployments or certify image contents.
3. **Protect data independently of the agent.** Keep the console private and require an external default-deny network policy covering every component. Exclude production data, private repositories, cloud identities and personal API keys. Require explicit approval for any model provider that will receive content. Treat stored tasks, transcripts, recordings and backups as sensitive. The [fork’s warning](https://github.com/ulrimi/ARTEX/blob/a38c0ca26e40c16a75e6f148ee4d39834ef62afe/README.md#L32-L49) explains which old state persists. Review existing permissions and retention separately.
4. **Document which protections apply.** Document the disabled data-transfer rule, its limited coverage and the distinction between engine approval, application approval and network enforcement. Distinguish fresh-install defaults from saved settings. Do not treat a screenshot, a prompt, a local-only console or a single rule change as proof of containment.

**If an affected Docker Hub image was previously used**, follow the [CSA incident guidance](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/11/CSA_research_note_trojanized_offensive_ai_tooling_20261106-csa-styled.pdf). Isolate the environment, preserve relevant logs, revoke affected access and replace the affected environment from a trusted source. This is conditional guidance. No past deployment was established in this review.
