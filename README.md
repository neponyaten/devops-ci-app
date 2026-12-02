# devops-ci-app

Flask-приложение для практической работы № 10. CI выполняет Pylint, pytest, сборку Docker-образа и smoke-тест. Ветка `main` публикует образ в GHCR с тегами коммита и `latest`.

- `GET /health` — состояние приложения.
- `GET /` — служба, версия и состояние.
- Образ `ghcr.io/neponyaten/devops-ci-app`.

Smoke-тест проверяет запуск Gunicorn с точкой входа `app.app:app` и ответ `/health`.
