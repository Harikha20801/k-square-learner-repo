# Day 1 start: this works on a laptop, but it is not ready for production.
# Today's task is to find what is wrong with it and fix it.
# Stage 1: Build dependencies
FROM python:3.12-slim AS build

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir --prefix=/install -r requirements.txt


# Stage 2: Final application image
FROM python:3.12-slim

WORKDIR /app

COPY --from=build /install /usr/local

COPY app ./app
COPY scripts ./scripts

RUN useradd --create-home appuser

USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)" || exit 1


CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
