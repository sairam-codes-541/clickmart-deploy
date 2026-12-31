FROM python:3.14-slim

ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000


CMD ["sh", "-c", "python manage.py migrate && python manage.py collectstatic --noinput && python manage.py shell -c 'import os; from django.contrib.auth import get_user_model; User = get_user_model(); email = os.getenv(\"DJANGO_SUPERUSER_EMAIL\"); username = os.getenv(\"DJANGO_SUPERUSER_USERNAME\"); password = os.getenv(\"DJANGO_SUPERUSER_PASSWORD\"); print(\"Superuser variables missing; skipping.\" if not all([email, username, password]) else (\"Superuser already exists; skipping.\" if User.objects.filter(email=email).exists() else (User.objects.create_superuser(username=username, email=email, password=password) and \"Production superuser created.\")))' && exec gunicorn clickmart_main.wsgi:application --bind 0.0.0.0:8000"]
