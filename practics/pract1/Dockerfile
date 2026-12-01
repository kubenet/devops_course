# syntax=docker/dockerfile:1
# ========== Stage 1: BUILDER — «стройплощадка» ==========
FROM python:3.14-slim AS builder

# uv берём из официального образа, версию фиксируем (парность с uv_build<0.14)
COPY --from=ghcr.io/astral-sh/uv:0.13 /uv /uvx /bin/

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=0
# UV_COMPILE_BYTECODE: прекомпиляция .pyc при сборке (быстрее старт)
# UV_LINK_MODE=copy: копирование вместо hardlink между слоями
# UV_PYTHON_DOWNLOADS=0: используем Python базового образа, не качаем свой

WORKDIR /app
# Слой 1: зависимости. Меняется редко -> кэш работает.
# README.md обязателен: pyproject ссылается на readme, uv_build его читает!
COPY pyproject.toml uv.lock README.md ./
RUN uv sync --locked --no-dev --no-install-project

# Слой 2: код проекта. Меняется часто -> пересобирается только этот слой.
COPY src ./src
# --no-editable КРИТИЧНО: ставим пакет «по-настоящему» в .venv,
# иначе .venv будет ссылаться на /app/src, которого в runtime не будет.
RUN uv sync --locked --no-dev --no-editable

# ========== Stage 2: RUNTIME — «дом без лесов» ==========
FROM python:3.14-slim AS runtime

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    TODO_DATA_PATH=/data/todos.json

RUN useradd --create-home --uid 10001 appuser \
 && mkdir -p /data && chown -R appuser:appuser /data

# Единственный мост из builder: готовое окружение, и больше ничего
COPY --from=builder /app/.venv /app/.venv

WORKDIR /app
USER appuser
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD python -c "import urllib.request as u; u.urlopen('http://127.0.0.1:8000/health', timeout=2)" || exit 1

CMD ["uvicorn", "src.todo_api.app:app", "--host", "0.0.0.0", "--port", "8000"]