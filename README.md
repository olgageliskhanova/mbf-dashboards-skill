# MBF — аналитика в Metabase и PostHog для ИИ-агентов

Скилл `mbf-dashboards` для сотрудников MBF. Ваш агент (Claude, Codex, ChatGPT) с ним:
- находит, на каком дашборде и в какой плитке лежит нужная метрика: деньги и подписки — в Metabase, поведение на платформе — в PostHog;
- даёт ссылку на дашборд с уже выставленными фильтрами;
- объясняет число так, как его читает аналитик MBF;
- у части плиток сам получает число: выполняет SQL готовой плитки с вашими датами и фильтрами. У остальных даёт ссылку — число с экрана присылаете вы;
- не пишет свой SQL и ничего не создаёт и не меняет в Metabase и PostHog: ни дашбордов, ни плиток, ни черновиков;
- если данных на дашбордах нет — честно говорит и отправляет к аналитику.

**Без подключённых коннекторов скилл не отвечает** — только подскажет, как их подключить. Чисел в скилле нет: данные агент видит через ваш доступ к Metabase и PostHog.

## Что нужно

1. Аккаунт в Metabase MBF; для вопросов о поведении — ещё доступ к проекту MBF в PostHog.
2. Коннектор Metabase в вашем агенте: адрес `https://metabase.mindbodyface.com/api/metabase-mcp`, вход своим логином Metabase.
3. Коннектор PostHog: адрес `https://mcp.posthog.com/mcp?readonly=true` (только чтение), вход своим логином PostHog. Подключён один из двух — скилл ответит только на свою часть вопросов.

**Закройте лишнее в самом коннекторе.** В claude.ai: Settings → Connectors → Metabase → права инструментов. Запретить всё, что начинается с `create_`, `update_`, `construct_`, а также `query` и `execute_query`. Оставить `read_resource`, `search`, `execute_question`, `execute_sql`. Тогда создать дашборд не выйдет даже случайно.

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

Скилл собирается автоматически каждый день из живых дашбордов Metabase и PostHog и правок аналитика. Новая версия появляется здесь, только если что-то изменилось. Файлы правит сборка — изменения через pull request не принимаются.

Вопросы и ошибки — аналитику.
