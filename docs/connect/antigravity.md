# Antigravity

**Поставить:** https://antigravity.google/docs

**Подхватывается само:**
- `GIGACODE.md` (или `GEMINI.md`) в рабочей папке и во всех родительских до корня репозитория [1];
- скиллы из `.agents/skills/` [2].

**Не подхватывается:** вложенные `tests/GIGACODE.md` и `tests/ui/GIGACODE.md`. Antigravity не читает правила из подпапок ниже рабочей папки, даже когда работает с файлами в них [1]. Поэтому корневой `GIGACODE.md` прямо отправляет агента читать `tests/GIGACODE.md` перед работой с тестами.

**Руками:** ничего. Личные скиллы - в `~/.gemini/config/skills/` (старый путь `~/.gemini/antigravity/skills/` считается устаревшим) [2].

**Проверить:** спросить "какие правила и скиллы загружены?" Отдельно проверить, что перед тестом агент открывает `tests/GIGACODE.md`.

**Хуки:** есть, `.agents/hooks.json`, события `PreToolUse` и `PostToolUse`. Формат свой: вход в camelCase, блокировка через `"decision": "deny"` в выводе, а не кодом выхода [3]. Хуки Claude Code Antigravity не читает; для него их нужно описать заново.

**Типовые проблемы:** файлы в `.agents/rules/` без frontmatter с полем `trigger` молча игнорируются [1]. В шаблоне `.agents/rules/` не используется.

1. https://antigravity.google/docs/rules.md
2. https://antigravity.google/docs/skills.md
3. https://antigravity.google/docs/hooks.md
