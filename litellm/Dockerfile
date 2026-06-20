FROM python:3.10-slim

RUN pip install --no-cache-dir 'litellm[proxy]'

WORKDIR /app

EXPOSE 4000

CMD ["litellm", "--config", "/app/config.yaml", "--port", "4000"]
