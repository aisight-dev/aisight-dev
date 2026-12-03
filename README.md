# Hi, I'm Yury 👋

**Software engineer who treats system design as the most important part of development.**

Every solution I build starts with a design shaped around the problem the client actually
needs solved, and every design is held to four principles: security, efficiency,
scalability for future growth, and fast delivery.

I am always looking for faster, more efficient ways to deliver, and I make a point of not
getting stuck in old paradigms or outdated tools. I recognised the potential of AI in software
development early and have focused on it since 2022. That depth of experience in AI
orchestration now lets me deliver sophisticated, enterprise-grade solutions on my own, taking
them from design through build, server setup, deployment, software updates and
server upgrades, and keeping everything running smoothly in production. Below is a selection of
that work.

---

## 🏗️ What I'm building (private repositories)

Most of my work is proprietary, so the code is private. Here is what it is and how it is run.

| Product | What it is | Scale |
|---|---|---|
| **SIM** | A self-hosted AI workspace for an organisation: chat with local or cloud models, meeting recording with transcription and speaker diarization, document authoring, knowledge bases, and switchable business modules. Began as an Open WebUI fork and was rewritten as first-party code under a written clean-room policy. | v3.38 · ~1,280 PRs since May 2026 · ~7,000 backend tests · online, local-network and air-gapped deployment profiles |
| **Meridian** | A modular organisation-management suite sold as a product: one codebase deploys as cloud, on-premises server, offline bundle and desktop app. AI is the connective tissue, not the product. | FastAPI modular monolith, ~40 modules · Postgres row-level security from day one · SvelteKit 5 · Tauri desktop · ~220 PRs since July 2026 |
| **SeniorVet** | A veterinary clinical AI workspace: retrieval tuned for clinical text (BM25 + pgvector + reranker), OCR of scanned records, crash-safe long-form audio capture. | Runs entirely on the clinic's own hardware |
| **SIMQX** | A clean-room enterprise AI platform core, written to strict, CI-enforced engineering rules. | Litestar + msgspec on Granian · Rust crates · free-threaded Python 3.14 ready · 90% coverage floor |
| **Vectora** | A sales CRM built on Frappe CRM that tells reps what needs doing: suggestion inbox, deal health, weekly planner, forecasting, two-way Acumatica ERP sync, offline field mode. | Vue 3 · Python / Frappe · ~2,300 commits and 70 releases Aug–Nov 2026 · in a pilot with a real sales team |

**How these are engineered**

- **Privacy enforced in code, not in a policy document.** Outbound redaction that fails closed, biometric consent for voiceprints, recording consent, audit trails that hold counts, never content.
- **Tenant isolation by the database.** Every tenant-owned table carries a row-level security policy that ships with its migration, and a review agent checks every table, query and job.
- **Architecture guarded by ratchets.** Module boundaries are enforced by a test whose allowed-edge count only ever goes down; formatters, licence gates and provenance scans run in CI.
- **Offline first.** Every product can be deployed on a network with no internet, and some on fully air-gapped hosts.

## 🚀 Inside Vectora: design notes

Vectora's code is private, but the thinking behind it is not. It is a heavily extended fork of
[Frappe CRM](https://github.com/frappe/crm), built from August to November 2026 and running in a pilot with a real sales team: a suggestion inbox and deal
health signals, a weekly planner, forecasting, two-way ERP sync, field mode for sites with no
reception, and an optional AI assistant designed on the assumption that prompt injection
*will* succeed.

The decisions and trade-offs behind the big features:

- [Two-way ERP sync](design/erp-sync.md): webhooks trigger, a nightly sweep guarantees correctness, and a write ledger handles the "did that PUT land?" case
- [Permissions and security](design/security-permissions.md): a real data boundary vs. UI chrome, and closing framework-level bypasses
- [Offline field mode](design/offline-field-mode.md): a permission-scoped snapshot and an exactly-once outbox over an unreliable line
- [AI assistant safety](design/ai-assistant-safety.md): prompt injection measured against real models, and an architecture that assumes it succeeds
- [How I lead AI agents](design/ai-agent-workflow.md): maps, enforced hooks, specialist review agents, spec-first plans and audits

## 🤖 How I use AI agents (one tool among many)

- **A map for every repo.** `CLAUDE.md` / `AGENTS.md` say what to read before each kind of task, and list the gotchas no index will tell you.
- **Hooks that enforce, not advise.** Agents cannot write to lockfiles, `.env` files or build output, cannot use broad `git add`, and formatters run on every edit.
- **Specialist review agents** for the places a bug is silent: tenant isolation, privacy, migrations, event contracts, free-threading, clean-room provenance, Svelte wiring.
- **Plan, then build.** Big features start as a written spec and a task plan with definition-of-done gates that I approve.
- **Measured, not quoted.** Gap audits and readiness audits compare the code against the plan, and every claim links to its evidence.

## 🧰 Stack

Python 3.14 · FastAPI · Litestar · SQLAlchemy 2 · Alembic · PostgreSQL + pgvector · Redis / Valkey ·
SvelteKit 5 · TypeScript · Tailwind · Rust · Tauri · Docker Compose · Helm · Nix ·
GitHub Actions · Ollama and OpenAI-compatible LLM serving · Claude Code

## 📫 Contact

📧 [yuryyuran@gmail.com](mailto:yuryyuran@gmail.com)
