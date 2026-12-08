# Gold Inheritance / Sync Record — ZX-Arcade-Content

**Gold source:** https://github.com/rinor-tech/engineering_playbook_gold  
**Gold version:** `v0.6.0`  
**Pinned source commit SHA:** `f22fecfcd5a647e07be9a6be2d22b8b48e1cf101`  
**Annotated tag object:** `85b033dc865224ebbdc59558415b3e857a59755a` (`v0.6.0`)  
**Project:** `rinor-tech/ZX-Arcade-Content`  
**Integration method:** managed copy (option B, default)  
**Last synchronized:** 2026-12-09 (Europe/Moscow)  
**Bootstrap profile:** minimal / adopt-existing  
**Task:** CUR-GOLD-050 (v0.6.0 pin sync; owner package GO includes scoped merge after checks)

## Канон
Единственный оригинал норм — `docs/governance/project-repository-standard.md` в исходном Gold SHA (локальная копия входит в dependency closure). Эта запись хранит pin и manifest, а **не** второй нормативный реестр.

Default managed-copy subset (profile `minimal`) = **ровно 4 файла** по контракту на pin SHA.

## Manifest (minimal Lite)
| Gold source path | Project target path | Source blob SHA | Project override? |
|---|---|---|---|
| `.cursor/rules/00-core-principles.mdc` | `.cursor/rules/00-core-principles.mdc` | `d75801700b9d6ead8f82bb2f0b5fe7f4ce3cdea8` | no |
| `.cursor/rules/90-local-project-overrides.mdc` | `.cursor/rules/90-local-project-overrides.mdc` | `525e037d4367b15a476c803d51e0db7fc1904aed` (template) → project-filled | **yes** |
| `docs/governance/project-repository-standard.md` | `docs/governance/project-repository-standard.md` | `d35d7eb5d1692d127ef52058380c3cb34978ebd0` | no |
| `docs/governance/proportionate-review-standard.md` | `docs/governance/proportionate-review-standard.md` | `b1f5fca876c4017e7e43d4a05163e729adee9ec0` | no |

## Project overrides / preserved local protections
- README legal/publication distinctions retained.
- Minimal Lite only; no empty tree sprawl.

## Sync notes (CUR-GOLD-050)
- Tier 0 pin updated to v0.6.0 (core baseline-first flags); Tier 2 QA/code folders **not** created.
- Cursor/Codex offline reopen: **NOT TESTED**.
- No Owner Access / PROD / live services changes.

## Archived obsolete Gold process rules (if any)
Нет активных alwaysApply process rules v0.2 для архивации в этом PR.

## Verification
- Cursor rules / Codex AGENTS offline reopen: **NOT TESTED**
- Core alwaysApply / Rule 32/40 IDE attachment: **NOT TESTED**
- No secrets added. No PROD/DNS/MX/admin grants / live services / Owner Access changed.

