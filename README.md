# MBF — навигация по дашбордам Metabase для ИИ-агентов

Скилл `mbf-dashboards` для сотрудников MBF. Ваш агент (Claude, Codex, ChatGPT) с ним:
- находит, на каком дашборде и в какой плитке лежит нужная метрика;
- даёт ссылку на дашборд с уже выставленными фильтрами;
- объясняет число так, как его читает аналитик MBF;
- не считает цифры по сырым таблицам и ничего не меняет в Metabase;
- если данных на дашбордах нет — честно говорит и отправляет к аналитику.

Чисел в скилле нет. Данные агент видит только через ваш доступ к Metabase.

## Что нужно

1. Аккаунт в Metabase MBF.
2. Коннектор Metabase в вашем агенте: адрес `https://metabase.mindbodyface.com/api/metabase-mcp`, вход своим логином Metabase.

## Как поставить

**Claude Code** — обновляется сам:
```
/plugin marketplace add olgageliskhanova/mbf-dashboards-skill
/plugin install mbf-dashboards@mbf-analytics
```
Затем `/plugin` → Marketplaces → `mbf-analytics` → включить автообновление.

**Claude (claude.ai, приложение)** — скачать [mbf-dashboards.zip](https://github.com/olgageliskhanova/mbf-dashboards-skill/raw/main/dist/mbf-dashboards.zip) и загрузить в настройках, раздел Skills. Сам не обновляется: раз в неделю-две скачайте и загрузите заново. Дата сборки — в начале скилла («Собрано: …»).

**Codex** — написать в чате Codex:
```
$skill-installer установи скилл https://github.com/olgageliskhanova/mbf-dashboards-skill/tree/main/plugins/mbf-dashboards/skills/mbf-dashboards
```
Обновить: удалить папку `~/.codex/skills/mbf-dashboards` и повторить команду.

**Другой агент** — скопировать папку `plugins/mbf-dashboards/skills/mbf-dashboards` туда, где агент берёт скиллы.

## Как обновляется

Скилл собирается автоматически каждый день из живых дашбордов Metabase и правок аналитика. Новая версия появляется здесь, только если что-то изменилось. Файлы правит сборка — изменения через pull request не принимаются.

Вопросы и ошибки — аналитику.
