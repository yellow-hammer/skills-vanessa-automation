# Навыки Vanessa Automation

Навык помогает писать сценарии [Vanessa Automation](https://github.com/Pr-Mex/vanessa-automation) на Gherkin, подбирать шаги из проекта и настраивать запуск.

## Установка

Запустите команду в корне проекта и выберите агентов.

```sh
npx skills add yellow-hammer/skills-vanessa-automation
```

Для [Skills CLI](https://github.com/vercel-labs/skills) нужны Git и Node.js 22.20 или новее. Cursor и Codex используют одну папку `.agents/skills/`. При выборе Claude Code утилита по умолчанию создаёт в `.claude/skills/` символические ссылки на оригиналы.

## Что входит в набор

Навыки описывают порядок работы над задачей. [Правила](rules/) задают требования к изменениям в файлах с подходящей маской. Для их применения вызывать навык не требуется. Skills CLI устанавливает только навыки.

| Навык | Для каких задач | Правила |
| --- | --- | --- |
| [vanessa-automation](skills/vanessa-automation/SKILL.md) | Подбор шагов Gherkin, настройка TestClient и проверка результата прогона | [Сценарии](rules/va-features.mdc), [Профиль VAParams](rules/va-run.mdc) |

## Лицензия

MIT, см. [LICENSE](LICENSE).
