### Run celery 

celery -A tasks worker --loglevel=INFO

celery -A tasks worker --loglevel=INFO --concurrency=2


### Checking count waiting task in redis:

Login to redis:

```
redis-cli -h 127.0.0.1 -p 6379:0
```

Check queue:

```
llen celery
```
