# DevOps CI/CD для Flask-сервиса

Учебный проект, в котором небольшой HTTP-сервис проходит путь от коммита до запуска на Ubuntu VM. GitHub Actions проверяет код, собирает Docker-образ и публикует его в GitHub Container Registry (GHCR). Ansible разворачивает образ по SHA коммита, а конвейер проверяет `/health` через Nginx.

[Успешный деплой](https://github.com/neponyaten/devops-ci-app/actions/runs/46979053333) · [Образ в GHCR](https://github.com/neponyaten/devops-ci-app/pkgs/container/devops-ci-app) · [Проверенный откат](https://github.com/neponyaten/devops-ci-app/actions/runs/46981320436)

## Как работает конвейер

```text
Коммит → Pylint → pytest → Docker build → smoke-тест /health
                                              │
                                        push в main
                                              ↓
                       GHCR → Ansible → Ubuntu VM → Nginx → /health
```

- **Pull request.** Pylint проверяет код, pytest проверяет ответы `/` и `/health`, а smoke-тест запускает собранный контейнер и проверяет JSON от `/health`. Docker запускает Gunicorn от пользователя `app` без прав root.
- **После слияния в `main`.** Конвейер публикует образ под полным SHA коммита и тегом `latest`, затем сверяет их digest. Self-hosted runner передаёт этот SHA в Ansible. После выкладки `curl --fail` проверяет `/health` через Nginx.
- **Версионные теги.** Git-тег вида `v1.0.0` публикует Docker-тег `1.0.0`.

Конфигурация проверок и выкладки находится в [workflow GitHub Actions](.github/workflows/ci.yml), роли настройки VM и запуска приложения — в [ansible/](ansible/).

## Локальный запуск

Нужны Git и запущенный Docker.

```bash
git clone https://github.com/neponyaten/devops-ci-app.git
cd devops-ci-app
docker build -t devops-ci-app:local .
docker run --rm -p 127.0.0.1:5000:5000 devops-ci-app:local
```

В другом терминале проверь оба эндпоинта.

```bash
curl --fail http://127.0.0.1:5000/health
curl --fail http://127.0.0.1:5000/
```

`/health` возвращает `{"status":"ok"}`. Ответ `/` содержит имя сервиса, его состояние и версию. Остановить контейнер можно через `Ctrl+C` в терминале запуска.

Для быстрой демонстрации можно запустить опубликованный образ из GHCR.

```bash
docker run --rm -p 127.0.0.1:5000:5000 ghcr.io/neponyaten/devops-ci-app:1.0.0
```

### Проверки без Docker

Выполни команды из корня проекта с Python 3.12.

```bash
python -m pip install -r app/requirements.txt -r requirements-dev.txt
python -m pylint app --score=no
python -m pytest -q
```

## Что показано на стенде

- **Выкладка.** [PR с Ansible и CD](https://github.com/neponyaten/devops-ci-app/pull/8) и [первый запуск на VM](https://github.com/neponyaten/devops-ci-app/actions/runs/46979053333). Тег запущенного контейнера совпал с SHA слияния.
- **Обновление.** После [изменения версии через PR](https://github.com/neponyaten/devops-ci-app/pull/9) сервис на VM вернул `1.1.0-chekunov`. [Запуск с обновлением](https://github.com/neponyaten/devops-ci-app/actions/runs/46980628050)
- **Откат.** [PR с `git revert`](https://github.com/neponyaten/devops-ci-app/pull/10) вернул прежний код. Конвейер собрал и развернул образ с новым SHA, а сервис снова вернул `1.0.0`. [Запуск с откатом](https://github.com/neponyaten/devops-ci-app/actions/runs/46981320436)
