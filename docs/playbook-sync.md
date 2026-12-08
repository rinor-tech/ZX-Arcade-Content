# Gold Inheritance / Sync Record — ZX-Arcade-Content

**Gold source:** https://github.com/rinor-tech/engineering_playbook_gold  
**Gold version:** `v0.5.0`  
**Pinned source commit SHA:** `d10f71a51ed19008d2cbd1332fe04387b04ff0c8`  
**Annotated tag object:** `1c1ecd8e52d9c03a2bed4809c6c9800b376be8b5` (`v0.5.0`)  
**Project:** `rinor-tech/ZX-Arcade-Content`  
**Integration method:** managed copy (option B, default)  
**Last synchronized:** 2026-12-09 (Europe/Moscow)  
**Bootstrap profile:** minimal / adopt-existing  
**Task:** CUR-GOLD-045 (QA severity + pin sync preparatory PR; **no merge** without separate owner GO)

## Канон
Единственный оригинал норм — `docs/governance/project-repository-standard.md` в исходном Gold SHA (локальная копия входит в dependency closure). Эта запись хранит pin и manifest, а **не** второй нормативный реестр.

Default managed-copy subset (profile `minimal`) = **ровно 4 файла** по контракту на pin SHA.

## Manifest (minimal Lite)
| Gold source path | Project target path | Source blob SHA | Project override? |
|---|---|---|---|
| `.cursor/rules/00-core-principles.mdc` | `.cursor/rules/00-core-principles.mdc` | `d43f5ed67451874886498f21e7a0daaf6fa892f7` | no |
| `.cursor/rules/90-local-project-overrides.mdc` | `.cursor/rules/90-local-project-overrides.mdc` | `525e037d4367b15a476c803d51e0db7fc1904aed` (template) → project-filled | **yes** |
| `docs/governance/project-repository-standard.md` | `docs/governance/project-repository-standard.md` | `d35d7eb5d1692d127ef52058380c3cb34978ebd0` | no |
| `docs/governance/proportionate-review-standard.md` | `docs/governance/proportionate-review-standard.md` | `b1f5fca876c4017e7e43d4a05163e729adee9ec0` | no |

## Project overrides / preserved local protections
- README legal/publication distinctions retained.
- Minimal Lite only; no empty tree sprawl.

## Sync notes (CUR-GOLD-045)
- Tier 0 pin updated for severity routing in proportionate-review-standard; Tier 2 QA/code folders **not** created (docs/media or no adopted Engineering package).
- Cursor/Codex offline reopen: **NOT TESTED**.
- No Owner Access / PROD / live services changes.

## Archived obsolete Gold process rules (if any)
Нет активных alwaysApply process rules v0.2 для архивации в этом PR.

## Verification
- Cursor rules / Codex AGENTS offline reopen: **NOT TESTED**
- Rule 32/40 IDE attachment (if present): **NOT TESTED**
- No secrets added. No PROD/DNS/MX/admin grants / live services / Owner Access changed.

