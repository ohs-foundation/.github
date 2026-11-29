<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ohs-foundation/.github/main/assets/ohs-logo-horizontal-reversed.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ohs-foundation/.github/main/assets/ohs-logo-horizontal.svg" />
  <img src="https://raw.githubusercontent.com/ohs-foundation/.github/main/assets/ohs-logo-horizontal.svg" alt="Open Health Stack Software Foundation" width="420" />
</picture>

**A [Linux Foundation](https://www.linuxfoundation.org/) project · Standards-based building blocks — as global goods — for advancing digital health and AI innovation**

[Website](https://ohs.foundation/) · [Docs](https://docs.ohs.foundation/) · [Start Here](#start-here) · [Pillars](#the-three-pillars) · [Get Involved](#get-involved) · [Discord](https://discord.gg/sfgUU7AHZT)

</div>

# Open Health Stack Software Foundation

The OHS Software Foundation builds and maintains **open, reusable building blocks for digital health** — standards-based libraries, SDKs, reference toolkits, and AI evaluation tooling designed for offline-capable, low-connectivity settings under neutral [Linux Foundation](https://www.linuxfoundation.org/) stewardship.

> **The shift we are built for:**
> - From vertical, single-program silos → **reusable building blocks**
> - From external vendor lock-in → **locally-owned innovation**
> - From bespoke integrations → **open standards and interoperability**

- **Mission, governance, membership, and events:** [ohs.foundation](https://ohs.foundation/)
- **Developer guides, architecture, versions, and codelabs:** [docs.ohs.foundation](https://docs.ohs.foundation/)
- **Source code, releases, and issue trackers:** [github.com/ohs-foundation](https://github.com/ohs-foundation)

---

## Start here

| If you want to… | Docs guide | Repositories |
|---|---|---|
| Understand the stack and adoption pathways | [Why Open Health Stack](https://docs.ohs.foundation/why-ohs/) · [Pathways](https://docs.ohs.foundation/overview/solutions-and-pathways/) | [Organization Overview](https://github.com/ohs-foundation) |
| Build **cross-platform** FHIR apps (Android, iOS, Desktop, Web) | [KMP FHIR SDK](https://docs.ohs.foundation/fhir-foundations/kmp-fhir-sdk/) · [Versions](https://docs.ohs.foundation/fhir-foundations/versions/) | [`kotlin-fhir`](https://github.com/ohs-foundation/kotlin-fhir) · [KMP SDK repos](https://github.com/orgs/ohs-foundation/repositories?q=topic:kmp-fhir-sdk) |
| Spin up an end-to-end **reference toolkit** locally | [Quickstart](https://docs.ohs.foundation/get-started/) · [OHS Player](https://docs.ohs.foundation/ohs-player/) | [`ohs-player`](https://github.com/ohs-foundation/ohs-player) · [`player-reference`](https://github.com/ohs-foundation/player-reference) |
| Add **access control** in front of a FHIR store | [Info Gateway](https://docs.ohs.foundation/fhir-foundations/info-gateway/) | [`fhir-gateway`](https://github.com/ohs-foundation/fhir-gateway) |
| Run **SQL-on-FHIR analytics** and pipelines | [FHIR Data Pipes](https://docs.ohs.foundation/fhir-foundations/fhir-data-pipes/) | [`fhir-data-pipes`](https://github.com/ohs-foundation/fhir-data-pipes) |
| Explore **AI benchmarks, evals, and Agent Skills** | [AI Commons](https://docs.ohs.foundation/why-ohs/#pillar-3-for-ai-commons-active) | [`ohs-labs`](https://github.com/ohs-foundation/ohs-labs) · [`labs-ohs-agent`](https://github.com/ohs-foundation/labs-ohs-agent) |
| Maintain an existing **native Android** FHIR app | [Android FHIR SDK (Maintenance)](https://docs.ohs.foundation/fhir-foundations/android-fhir/) | [`android-fhir`](https://github.com/ohs-foundation/android-fhir) |

New to the codebase? Follow the [Tutorials and Codelabs](https://docs.ohs.foundation/tutorials-and-codelabs/) or pick up a [`good first issue`](https://github.com/search?q=org%3Aohs-foundation+label%3A%22good+first+issue%22+state%3Aopen&type=issues).

---

## The three pillars

| # | Pillar | Focus | Docs | Status |
|---|---|---|---|---|
| **01** | [**FHIR Foundations**](#pillar-01-fhir-foundations) | Core KMP FHIR libraries, KMP FHIR SDK, backend gateway & analytics, legacy Android SDK | [Docs](https://docs.ohs.foundation/fhir-foundations/) | Active |
| **02** | [**OHS Player**](#pillar-02-ohs-player) | Composable multiplatform reference toolkit (client app, web portal, backend, infra, declarative UI) | [Docs](https://docs.ohs.foundation/ohs-player/) | Active (Alpha Release) |
| **03** | [**AI Commons & OHS Labs**](#pillar-03-ai-commons-and-ohs-labs) | Neutral collaboration on health AI evals, `gHBench`, Agent Skills, and applied experiments | [Docs](https://docs.ohs.foundation/why-ohs/#pillar-3-for-ai-commons-active) | Active |

### Pillar 01: FHIR Foundations

[Docs Overview](https://docs.ohs.foundation/fhir-foundations/) · [KMP FHIR SDK](https://docs.ohs.foundation/fhir-foundations/kmp-fhir-sdk/) · [Platform Support](https://docs.ohs.foundation/fhir-foundations/platform-support/) · [Versions](https://docs.ohs.foundation/fhir-foundations/versions/) · [GitHub Collection](https://github.com/orgs/ohs-foundation/repositories?q=topic:ohs-fhir-foundations)

> **Choosing an SDK:** For new Android and cross-platform apps (Android, iOS, JVM desktop, Web Wasm/JS), start with the **Kotlin Multiplatform (KMP) FHIR SDK** (`dev.ohs.fhir`). [`android-fhir`](https://github.com/ohs-foundation/android-fhir) is in **Maintenance** mode for existing native Android View applications.

| Repository | Layer | Role | Docs | Maturity |
|---|---|---|---|---|
| [`kotlin-fhir`](https://github.com/ohs-foundation/kotlin-fhir) | Core Library | Lean, fast HL7® FHIR® R4/R4B/R5 data model and serialization (`fhir-model`) | [Guide](https://docs.ohs.foundation/fhir-foundations/kotlin-fhir/) | Stable (`1.0.0`) |
| [`kotlin-fhirpath`](https://github.com/ohs-foundation/kotlin-fhirpath) | Core Library | Kotlin Multiplatform FHIRPath expression engine (`fhir-path`) | [Guide](https://docs.ohs.foundation/fhir-foundations/kotlin-fhirpath/) | Beta |
| [`kotlin-fhir-engine`](https://github.com/ohs-foundation/kotlin-fhir-engine) | KMP FHIR SDK | On-device SQLite storage, typed search, and server sync (`fhir-engine`) | [Guide](https://docs.ohs.foundation/fhir-foundations/kotlin-fhir-engine/) | Alpha |
| [`kotlin-fhir-data-capture`](https://github.com/ohs-foundation/kotlin-fhir-data-capture) | KMP FHIR SDK | Compose Multiplatform FHIR Questionnaire forms & extraction (`fhir-data-capture`) | [Guide](https://docs.ohs.foundation/fhir-foundations/kotlin-fhir-data-capture/) | Alpha |
| [`kotlin-fhir-workflow`](https://github.com/ohs-foundation/kotlin-fhir-workflow) | KMP FHIR SDK | Clinical workflow patterns and `PlanDefinition/$apply` (`fhir-workflow`) | [KMP SDK](https://docs.ohs.foundation/fhir-foundations/kmp-fhir-sdk/) | Alpha |
| [`kotlin-fhir-knowledge`](https://github.com/ohs-foundation/kotlin-fhir-knowledge) | KMP FHIR SDK | On-device FHIR NPM package install & canonical lookup (`fhir-knowledge`) | [KMP SDK](https://docs.ohs.foundation/fhir-foundations/kmp-fhir-sdk/) | Alpha |
| [`fhir-gateway`](https://github.com/ohs-foundation/fhir-gateway) | Back-end SDK | Access-control and privacy reverse proxy in front of any FHIR store | [Guide](https://docs.ohs.foundation/fhir-foundations/info-gateway/) | Stable |
| [`fhir-data-pipes`](https://github.com/ohs-foundation/fhir-data-pipes) | Back-end SDK | Pipelines transforming FHIR resources into SQL-on-FHIR analytics views | [Guide](https://docs.ohs.foundation/fhir-foundations/fhir-data-pipes/) | Stable |
| [`android-fhir`](https://github.com/ohs-foundation/android-fhir) | Legacy Android | Native Android View libraries for offline storage, SDC, and CQL | [Guide](https://docs.ohs.foundation/fhir-foundations/android-fhir/) | Maintenance |

### Pillar 02: OHS Player

[Docs Overview](https://docs.ohs.foundation/ohs-player/) · [Architecture](https://docs.ohs.foundation/ohs-player/architecture/) · [Quickstart](https://docs.ohs.foundation/get-started/) · [GitHub Collection](https://github.com/orgs/ohs-foundation/repositories?q=topic:ohs-player)

> **Reference toolkit, not a finished product.** OHS builds reusable blocks and reference stacks that ministries, NGOs, and partners adapt and own.

| Repository | Role | Docs |
|---|---|---|
| [`ohs-player`](https://github.com/ohs-foundation/ohs-player) | Reference toolkit overview and entry point | [Overview](https://docs.ohs.foundation/ohs-player/) |
| [`player-reference`](https://github.com/ohs-foundation/player-reference) | Multiplatform frontline client app (Android, iOS, Desktop, Web) | [Client App](https://docs.ohs.foundation/components/client-app/) |
| [`ohs-player-reference-web-portal`](https://github.com/ohs-foundation/ohs-player-reference-web-portal) | Web portal for managing facilities, teams, and workforce hierarchies | [Web Portal](https://docs.ohs.foundation/components/web-portal/) |
| [`ohs-player-reference-backend`](https://github.com/ohs-foundation/ohs-player-reference-backend) | Custom backend endpoints and Info Gateway access-checker plugins | [Backend](https://docs.ohs.foundation/components/reference-backend/) |
| [`ohs-player-reference-infrastructure`](https://github.com/ohs-foundation/ohs-player-reference-infrastructure) | Docker Compose setup, environment scripts, and container wiring | [Infrastructure](https://docs.ohs.foundation/components/reference-infrastructure/) |
| [`player-client`](https://github.com/ohs-foundation/player-client) | Declarative Compose Multiplatform UI library powered by SQL-on-FHIR ViewDefinitions | [Configuration Model](https://docs.ohs.foundation/ohs-player/configuration-model/) |
| [`player-reference-ig`](https://github.com/ohs-foundation/player-reference-ig) | FHIR Implementation Guide for declarative Player screens and workflows | [Configuration IG](https://docs.ohs.foundation/ohs-player/configuration-ig/) |

See also [`player-reference-examples`](https://github.com/ohs-foundation/player-reference-examples) for runnable application variants wired to HAPI FHIR and Medplum backends.

### Pillar 03: AI Commons and OHS Labs

[AI Commons in Docs](https://docs.ohs.foundation/why-ohs/#pillar-3-for-ai-commons-active) · [Projects Page](https://ohs.foundation/projects.html#ai) · [Working Groups](https://ohs.foundation/community.html#working-groups)

A neutral, model-agnostic space for safe, effective, and verifiable AI in global health — developed alongside the WHO and ecosystem partners:

- **Benchmarking (`gHBench`):** Shared evaluation infrastructure for global health AI use cases.
- **AI Evals Working Group:** Open lifecycle evaluation playbooks, harnesses, and rubrics across model selection, pre-deployment staging, and continuous quality improvement.
- **OHS Labs & Agent Skills:** Rapid applied AI prototypes and open [`SKILL.md` skills](https://github.com/ohs-foundation/labs-ohs-agent/tree/main/skills) for building FHIR apps with coding agents (see [*The "FHIR Tax" Is Shrinking*](https://ohs.foundation/blog/fhir-standards-tax.html)).

| Repository | Focus |
|---|---|
| [`ohs-labs`](https://github.com/ohs-foundation/ohs-labs) | Applied AI experiments and the OHS Labs micro-site |
| [`labs-ohs-agent`](https://github.com/ohs-foundation/labs-ohs-agent) | Agentic coding benchmark and open Agent Skills for OHS libraries |
| [`fhir-pipes-rs`](https://github.com/ohs-foundation/fhir-pipes-rs) | High-speed Rust / DuckDB exploration of SQL-on-FHIR pipelines |

**Docs, Website & Technical Specs:** [`ohs-docs`](https://github.com/ohs-foundation/ohs-docs) ([docs.ohs.foundation](https://docs.ohs.foundation/)) · [`ohs-sf-website`](https://github.com/ohs-foundation/ohs-sf-website) ([ohs.foundation](https://ohs.foundation/)) · [`technical-docs`](https://github.com/ohs-foundation/technical-docs) (community RFCs & design principles)

---

## Get involved

### Contributing

Contributions of every kind — code, documentation, testing, design, and deployment feedback — are welcome, and **contributing never requires Foundation membership**.

- **Pick up an issue:** Browse open [`good first issue`](https://github.com/search?q=org%3Aohs-foundation+label%3A%22good+first+issue%22+state%3Aopen&type=issues) tasks across the organization, or review each repo's `CONTRIBUTING.md` and [Resources & Contributing](https://docs.ohs.foundation/resources/).
- **Contribute docs:** Use the [`ohs-docs` submission pack](https://github.com/ohs-foundation/ohs-docs/tree/main/contributing/submission-pack) for guides, setup recipes, and architectural references.
- **Report a vulnerability:** Please follow the target repository's security policy and never open public issues for security vulnerabilities.
- **Code of Conduct:** Participation is governed by the [OHS Software Foundation Code of Conduct](https://github.com/ohs-foundation/.github/blob/main/CODE_OF_CONDUCT.md).

### Community

- 💬 **Chat:** [Join us on Discord](https://discord.gg/sfgUU7AHZT)
- 📅 **Community calls & events:** [Upcoming Events](https://ohs.foundation/community.html#events) · [Subscribe to the Google Calendar](https://calendar.google.com/calendar/u/0?cid=Y184ZmEyNmMzMGEzMTI3YzQ2YmViMWVjOTlmYmFlM2ZlY2Q4OTVkYzQzNmU2YTk5OGQzMDY4Zjc1ODU1ZTUyMThiQGdyb3VwLmNhbGVuZGFyLmdvb2dsZS5jb20)
- 🧪 **Working groups:** [Register interest for AI Commons Working Groups](https://ohs.foundation/community.html#working-groups)
- 📬 **Updates & news:** [Subscribe to the newsletter](https://ohs.foundation/community.html#subscribe) · [Read the Blog](https://ohs.foundation/blog.html) · [LinkedIn](https://www.linkedin.com/company/ohs-sf/)
- 📨 **General contact:** [hello@ohs.foundation](mailto:hello@ohs.foundation)

### Governance and membership

OHS-SF is a vendor-neutral, community-governed project hosted by the Linux Foundation. Read the Foundation charter, governance structure, and membership pathways on [ohs.foundation/foundation.html](https://ohs.foundation/foundation.html#governance) ([Membership](https://ohs.foundation/foundation.html#membership)).

---

## About and license

Open Health Stack launched in 2023 — initiated at Google in collaboration with the World Health Organization and a global developer community — as a suite of Digital Public Goods for FHIR-native digital health. OHS transitioned into an independent, community-owned umbrella project at the Linux Foundation to steward these building blocks for the long term.

OHS components are released under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a repository states otherwise.

<sub>HL7® and FHIR® are registered trademarks of Health Level Seven International. Use does not constitute endorsement.</sub>
