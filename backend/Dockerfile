FROM python:3.11-slim

WORKDIR /app

RUN useradd -m appuser

COPY app.py .

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080')" || exit 1

CMD ["python", "app.py"]
