# AGENTS.md — ZX-Arcade Content

Этот проект использует Gold Lite `v0.8.0` (полный source SHA в [docs/playbook-sync.md](docs/playbook-sync.md)). До работы прочитай `.cursor/rules/00-core-principles.mdc`, `.cursor/rules/90-local-project-overrides.mdc`, `docs/governance/project-repository-standard.md`, `docs/governance/proportionate-review-standard.md` и релевантную TASK; остальные зависимости — по manifest и необходимости. Не полагайся на напоминание владельца.

TASK с целью/границами может прийти как короткая фраза владельца: зарегистрируй её в Git при начале работы без процессного предупреждения. Не выходи за scoped owner GO. LOW — self-check, MEDIUM — один независимый review, HIGH — по risk standard. Никаких самоссылочных SHA-коммитов или отдельных PR ради отчёта. PROD, DNS/MX, реальные данные, секреты и опасные операции требуют отдельного owner approval. Cloud First: работай через Git в облаке по умолчанию; локальный clone только по необходимости, с соблюдением ограничений данных и GO. Создавай проектные файлы внутри PROJECT_ROOT, временные — в gitignored `.tmp/`, управляемые worktree — настраиваемый `WORKTREE_ROOT`; штатный Cursor и автоматические служебные записи инструментов — исключение, не изменения их конфигурации агентом. Перед внешней записью укажи что/куда/зачем, постоянные внешние артефакты и секреты требуют явного GO.

## Project-specific notes
- Content/manifest changes need scoped TASK; do not rewrite legal_status casually.
