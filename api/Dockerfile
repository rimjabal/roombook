FROM python:3.12-slim

LABEL org.opencontainers.image.authors="Rim JABAL" \
      org.opencontainers.image.version="1.0" \
      org.opencontainers.image.title="roombook-api"

WORKDIR /app

# Dependances avant le code : la couche reste en cache tant que
# requirements.txt ne change pas.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd --create-home appuser
USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
