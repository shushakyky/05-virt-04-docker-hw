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
