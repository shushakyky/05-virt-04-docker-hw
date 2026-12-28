# Домашнее задание к занятию 5 «Практическое применение Docker»

### Выполнил: Шушнов Александр

Fork проекта: https://github.com/shushakyky/shvirtd-example-python

---

## Задача 0

`docker-compose` не установлен, `docker compose` версии v5.8.1:

![compose version](img/01-compose-version.png)

---

## Задача 1

[Dockerfile.python](https://github.com/shushakyky/shvirtd-example-python/blob/main/Dockerfile.python), multistage: в первом этапе зависимости ставятся в venv, в итоговый образ копируются только venv и код.

```dockerfile
# Этап сборки: ставим зависимости в виртуальное окружение
FROM python:3.12-slim AS builder
WORKDIR /app
RUN python -m venv /app/venv
COPY requirements.txt .
RUN /app/venv/bin/pip install --no-cache-dir -r requirements.txt

# Итоговый образ: только окружение и код приложения
FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /app/venv /app/venv
COPY . .
ENV PATH="/app/venv/bin:$PATH"
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5000"]
```

[.dockerignore](https://github.com/shushakyky/shvirtd-example-python/blob/main/.dockerignore) исключает из образа `.git`, `.env`, конфиги прокси и документацию.

![build](img/02-build.png)

---

## Задача 3

[compose.yaml](https://github.com/shushakyky/shvirtd-example-python/blob/main/compose.yaml), `proxy.yaml` подключён через `include`, значения переменных берутся из `.env`:

```yaml
include:
  - proxy.yaml

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.python
    restart: always
    environment:
      DB_HOST: db
      DB_USER: ${MYSQL_USER}
      DB_PASSWORD: ${MYSQL_PASSWORD}
      DB_NAME: ${MYSQL_DATABASE}
    networks:
      backend:
        ipv4_address: 172.20.0.5
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mysql:8
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
    networks:
      backend:
        ipv4_address: 172.20.0.10
    healthcheck:
      # проверка по TCP: временный сервер при инициализации порт 3306 не слушает
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$$MYSQL_ROOT_PASSWORD"]
      interval: 5s
      timeout: 5s
      retries: 20

volumes:
  db_data:
```

`web` стартует после того, как `db` пройдёт healthcheck, иначе приложение обращается к ещё не готовой базе.

![compose up](img/03-compose-up.png)

SQL-запрос:

![sql](img/04-sql.png)

Остановка проекта:

![compose down](img/05-compose-down.png)

---

## Задача 4

ВМ в Yandex Cloud: Ubuntu 22.04, 2 vCPU (20%), 2 ГБ RAM, прерываемая. Docker установлен скриптом `get.docker.com`.

Скрипт [deploy.sh](https://github.com/shushakyky/shvirtd-example-python/blob/main/deploy.sh) скачивает fork в `/opt` и запускает проект:

```bash
#!/bin/bash
# Скачивает fork-репозиторий в /opt и запускает проект
set -euo pipefail

REPO="${1:-https://github.com/shushakyky/shvirtd-example-python.git}"
DIR=/opt/shvirtd-example-python

if [ -d "$DIR/.git" ]; then
    git -C "$DIR" pull
else
    git clone "$REPO" "$DIR"
fi

cd "$DIR"
docker compose up -d --build
docker compose ps
```

![deploy](img/08-deploy.png)

Проверка `http://46.21.244.221:8090` через [check-host.net](https://check-host.net/check-report/645e9ffek13b). Из всех стран ответ 200, кроме узлов в Иране, у них таймаут:

![check-host](img/09-check-host.png)

SQL-запрос на сервере. В `request_ip` записались внешние адреса узлов check-host, то есть IP клиента доходит до приложения через Nginx и HAProxy:

![sql на сервере](img/10-sql-server.png)

Fork: https://github.com/shushakyky/shvirtd-example-python

---

## Задача 6

В dive видно, что `/bin/terraform` добавлен последним слоем (`COPY dist/linux/amd64/terraform /bin/terraform`):

![dive](img/06-dive.png)

Образ сохранён через `docker save`. dive показывает digest распакованного слоя, а в архиве слои сжаты и названы по другому хешу, поэтому нужный файл взят из `manifest.json`: это последний слой в списке. Из него извлечён `bin/terraform`:

![terraform](img/07-terraform.png)
