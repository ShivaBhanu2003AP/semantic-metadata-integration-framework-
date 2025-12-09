FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY semantic_fair_project ./semantic_fair_project
ENV PYTHONUNBUFFERED=1
WORKDIR /app/semantic_fair_project
EXPOSE 8000
CMD ["python","manage.py","runserver","0.0.0.0:8000"]
