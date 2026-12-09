# Gold Inheritance / Sync Record — ZX-Arcade Content

**Gold source:** https://github.com/rinor-tech/engineering_playbook_gold  
**Gold version:** `v0.8.0`  
**Pinned source commit SHA:** `76c10bece567ba14bd6a67c411f88fa47671758f`  
**Annotated tag object:** `93e282c070b76b333de6a9ae6703e25501cd6bb6` (`v0.8.0`)  
**Project:** `rinor-tech/ZX-Arcade-Content`  
**Integration method:** managed copy (option B, default)  
**Last synchronized:** 2026-12-09 (Europe/Moscow)  
**Bootstrap profile:** minimal / adopt-existing  
**Task:** CUR-GOLD-055 (v0.8.0 pin sync; owner package GO includes scoped merge after checks)

## Канон
Единственный оригинал норм — `docs/governance/project-repository-standard.md` в исходном Gold SHA (локальная копия входит в dependency closure). Эта запись хранит pin и manifest, а **не** второй нормативный реестр.

Default managed-copy subset (profile `minimal`) = **ровно 4 файла** по контракту на pin SHA. Tier 2 engineering + independent QA — **optional** extensions for source-code projects; do not change Tier 0.

## Manifest (minimal Lite)
| Gold source path | Project target path | Source blob SHA | Project override? |
|---|---|---|---|
| `.cursor/rules/00-core-principles.mdc` | `.cursor/rules/00-core-principles.mdc` | `fe1252d24873083b9c9634b5868e94bd44bd3472` | no |
| `.cursor/rules/90-local-project-overrides.mdc` | `.cursor/rules/90-local-project-overrides.mdc` | `525e037d4367b15a476c803d51e0db7fc1904aed` (template) → project-filled | **yes** |
| `docs/governance/project-repository-standard.md` | `docs/governance/project-repository-standard.md` | `e2f9aa7288ee1a28ccbd210c397e139b49acac34` | no |
| `docs/governance/proportionate-review-standard.md` | `docs/governance/proportionate-review-standard.md` | `b1f5fca876c4017e7e43d4a05163e729adee9ec0` | no |

## Entrypoints (auto-read)
| Path | Role | Notes |
|---|---|---|
| `AGENTS.md` | Universal agent entry | Based on Gold template `5cea32ed5af606467be569261bf8265b619b55af`; preserves project-specific / historical sections; pin `v0.8.0` |
| `CLAUDE.md` | Claude Code entry | Exact Gold content `43c994c2d3617f947bcb5adf1933e21dabe46bb5` (`@AGENTS.md`); no Claude-specific extras present before sync |
| `.cursor/rules/00-core-principles.mdc` | Cursor alwaysApply core | `alwaysApply: true`; blob `fe1252d24873083b9c9634b5868e94bd44bd3472` |

## Project overrides / preserved local protections
- README legal/publication distinctions retained.
- Minimal Lite only; no empty tree sprawl.

## Sync notes detail
- Tier 0 pin only; Tier 2 QA/code folders **not** created.

## Sync notes (CUR-GOLD-055)
- Pin updated v0.8.0 / peeled `76c10bece567ba14bd6a67c411f88fa47671758f` (annotated tag object `93e282c070b76b333de6a9ae6703e25501cd6bb6`).
- Changed managed blobs vs v0.6.0: core `fe1252d24873083b9c9634b5868e94bd44bd3472`, contract `e2f9aa7288ee1a28ccbd210c397e139b49acac34`; AGENTS entrypoints + root `CLAUDE.md`.
- Risk / override template / Tier2+QA optional package blobs **unchanged** — preserved as installed.
- Cumulative-release extension / CI: **not newly activated**. KPBS open PR #72 (CUR-GOLD-048) left untouched beyond this main pin.
- Cursor/Codex/Claude IDE attachment & fresh discovery: see Gold report CUR-GOLD-055 (Cloud may be NOT VERIFIED; local NOT TESTED).
- No Owner Access / PROD / live services / product code / secrets changes.

## Archived obsolete Gold process rules (if any)
Нет активных alwaysApply process rules v0.2 для архивации в этом PR.

## Verification
- Cursor / Codex / Claude Cloud discovery: pending CUR-GOLD-055 matrix (may be NOT VERIFIED)
- Local modes: **NOT TESTED**
- Core alwaysApply / Rule 32/40 IDE attachment: **NOT TESTED**
- No secrets added. No PROD/DNS/MX/admin grants / live services / Owner Access changed.
