celery -A tasks worker --loglevel=INFO

celery -A tasks worker --loglevel=INFO --concurrency=2