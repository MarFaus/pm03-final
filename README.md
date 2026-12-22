<p align="center"><img src="media/screenshots/00-banner.png" alt="Cloud Application — итоговый проект ПМ.03" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/version-0.9.0-5d7468" alt="version">
<img src="https://img.shields.io/badge/Python-3.12-4f6175" alt="python">
<img src="https://img.shields.io/badge/FastAPI-REST-5d7468" alt="fastapi">
<img src="https://img.shields.io/badge/PostgreSQL-16-4f6175" alt="postgres">
<img src="https://img.shields.io/badge/Docker-Compose-8a7356" alt="compose">
<img src="https://img.shields.io/badge/smoke-5%2F5-5d7468" alt="tests">
</p>

Итоговый проект модуля **ПМ.03 «Разработка программного обеспечения облачных систем»**: REST API, его развёртывание, мониторинг, учебный отказ и восстановление.

**[Отчёт ЛР 60](report/) · [Видео демонстрации](media/demo-pm03.mp4) · [Runbook](docs/operations/runbook.md) · [Чек-лист приёмки](docs/operations/acceptance60.md)**

## Демонстрация

<p align="center"><img src="media/demo.gif" alt="Демонстрация стенда" width="100%"></p>

Полная запись с живого стенда: [media/demo-pm03.mp4](media/demo-pm03.mp4).

## Архитектура

<p align="center"><img src="media/screenshots/01-architecture.png" alt="Архитектура" width="100%"></p>

## Показ

| Swagger UI | Отказ без токена |
|:--:|:--:|
| ![Swagger](media/screenshots/03-swagger.png) | ![401](media/screenshots/06-auth-401.png) |
| **Grafana: норма** | **Grafana: инцидент** |
| ![ok](media/screenshots/07-grafana-ok.png) | ![down](media/screenshots/10-grafana-down.png) |
| **Диагностика** | **После восстановления** |
| ![incident](media/screenshots/08-incident.png) | ![restored](media/screenshots/11-restored.png) |
| **Prometheus: отказ** | **Prometheus: восстановление** |
| ![pdown](media/screenshots/09-prometheus-down.png) | ![prec](media/screenshots/12-prometheus-recovery.png) |

## Что умеет

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/status`, `/health` | состояние приложения |
| GET | `/status/dependencies` | база данных и сервис уведомлений |
| GET | `/services/` | список облачных сервисов |
| POST/GET/DELETE | `/objects` | файловые объекты (до 5 МБ) |
| GET | `/auth/me` | проверка токена Bearer, без него 401 |

## Запуск

```bash
docker build --network host -t cloud-application:0.9.0 .
docker build --network host -t cloud-notification:0.8 notification
cd deploy && docker compose -f compose.yaml up -d
```

Compose ждёт файлы секретов и `.env` на сервере, их в репозитории нет; шаблон настроек — `.env.example`. Порядок подготовки — в [runbook](docs/operations/runbook.md).

```bash
docker compose exec app python -m app.make_token operator   # токен на 15 минут
python -m pytest tests/test_auth.py tests/test_lr48_api.py
```

## Приёмка

| Проверка | Результат |
|---|:--:|
| Контейнеры и зависимости | ✅ |
| Smoke-тесты по HTTPS (5 из 5) | ✅ |
| Доступ по токену, отказ без него | ✅ |
| Копия и пробное восстановление БД | ✅ |
| Отказ app, диагностика, восстановление | ✅ |

## Ограничения

Стенд учебный, один узел. Учётных записей нет: токен выдаёт оператор, изменяющие маршруты `/objects` пока открыты. Восстановление тома с файлами не проверялось.
