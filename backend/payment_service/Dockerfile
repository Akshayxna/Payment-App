FROM python:3.10-slim

WORKDIR /app

COPY payment_service/requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY common ./common
COPY payment_service/src ./src

ENV PYTHONPATH=/app
EXPOSE 8000

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
