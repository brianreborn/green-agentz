# green-zkillz skills

Package name: **green-zkillz**. Its folder contains the orchestrator, scripts,
contracts, and GDICT assets.

Pipeline order: probe → bootstrap → ingest → format → deploy.
Orchestrator: `green-zkillz/`.
Machine-readable catalog index: [`index.json`](index.json).

Additional bundled skills (work standalone and within the suite per `REQ-SYS-07`):
- `etioz/` — Software Requirements Matrix discipline (`awaiting-ratification`)
- `artemis-android-skill/` — vendored Android automation skill (`Apache-2.0`)
- `use_freebsd_style/` — FreeBSD FDP-Primer, `mdoc(7)`, and `style(9)` guidance
- `use_prolog/` — core symbolic Prolog/Datalog reasoning regime (also compiled as `use-prolog` frame in `green-roomz`)

Install and example prompts:
[docs/green-zkillz/QUICK-INSTALL.md](../docs/green-zkillz/QUICK-INSTALL.md).
Auto-compact: [session compaction](../docs/architecture/session-compaction.md).
