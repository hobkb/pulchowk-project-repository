# Backend image, shared by the Django API and the Celery worker.
# Development use: docker-compose.yml bind-mounts the source over /app, so
# code edits reload without a rebuild. Rebuild after changing requirements.txt:
#   docker compose up --build
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    HF_HOME=/root/.cache/huggingface

WORKDIR /app

# CPU-only PyTorch first, so sentence-transformers does not pull the
# multi-gigabyte CUDA build.
RUN pip install torch --index-url https://download.pytorch.org/whl/cpu

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

EXPOSE 8000
