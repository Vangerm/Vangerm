# Антон Кудряшев · Python backend

**FastAPI · asyncio · PostgreSQL · NATS · Docker**

Пишу сервисы, которые работают в проде: платежи, очереди, фоновые задачи, метрики.
Веду проект целиком — от схемы БД и API до деплоя, мониторинга и разбора инцидентов.

С 2025 года развиваю коммерческий подписочный сервис (Telegram + оплата):
**4 сервиса** в Docker, **403 пользователя**, **150 активных ключей**, **~90 платежей в месяц**, работа 24/7.

---

## Что посмотреть

| Репозиторий | О чём |
|---|---|
| **[ns-payments](https://github.com/Vangerm/ns-payments)** | Платёжный вебхук-сервис: сверка платежа у провайдера (телу запроса не доверяю), идемпотентность на уровне БД, фискализация не блокирует зачисление, событие в NATS. 28 тестов без сети, мутационное тестирование, CI с `alembic check`, MIT. |
| **[ns-worker](https://github.com/Vangerm/ns-worker)** | Воркер фоновых задач: NATS JetStream, повтор с экспоненциальной задержкой и dead letter, планировщик с изоляцией ошибок, параллельный опрос площадок с лимитом конкуренции. 30 тестов без NATS. |
| **[ns-keys](https://github.com/Vangerm/ns-keys)** | Слой данных подписок и ключей: модели SQLAlchemy 2, репозитории, жизненный цикл (продление от `max(now, expires_at)`, истечение одним UPDATE, ротация), миграции Alembic. 15 тестов, CI проверяет миграции на PostgreSQL. |
| **[ns-ops](https://github.com/Vangerm/ns-ops)** | Мониторинг и восстановление как код: Prometheus + Alertmanager + blackbox + Grafana в compose, 23 правила (20 алертов), дашборды через provisioning, бекап с проверкой восстановления, 4 ранбука. |
| **[aiogram_bot_template](https://github.com/Vangerm/aiogram_bot_template)** | Каркас Telegram-бота: aiogram 3 + aiogram-dialog, i18n, NATS publisher/consumer, docker-compose с NATS и UI. |
| **[CBS_NEWS_BOT](https://github.com/Vangerm/CBS_NEWS_BOT)** | Сбор новостей VK → публикация в Telegram: JetStream, отложенная публикация, обработка медиа-групп. |

## Стек

```
Python 3.12 (asyncio, typing) · FastAPI, pydantic v2
SQLAlchemy 2 (async), PostgreSQL, Alembic · Redis
NATS / JetStream, RabbitMQ
aiogram 3, aiogram-dialog, Fluent i18n
pytest, httpx, ruff · Docker, docker-compose · GitHub Actions
Prometheus, Grafana · nginx (reverse proxy, stream) · Linux, bash
```

## Как я работаю

- **CI на каждый PR:** тесты, линт, проверка что миграции применяются с нуля.
- **Релизы через теги:** сборка и публикация Docker-образов, тег версии в git.
- **Канареечный выкат:** сначала один сервер, потом остальные; при регрессии — откат.
- **Решения фиксирую письменно:** в README — какой компромисс выбран, почему и что дальше.
- **Инциденты разбираю по логам:** разбор после каждого релиза, а не «когда сломалось».

---

Telegram: [@vangerm47](https://t.me/vangerm47) · anton-1996@ya.ru
