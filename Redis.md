### Instaling REDIS


**On Linux**
```
sudo apt-get install redis-server
```

**On docker**
```
docker run -v /resources/redis:/usr/local/etc/redis \
--name myredis redis redis-server /usr/local/etc/redis/redis.conf \
-p "6379:6379" \
-d redis:latest
```


### Run redis:


```
docker run --name redis -p 6379:6379 -d redis
```

### Run Redis client:


```
redis-cli -h 127.0.0.1 -p 11002 -n 0 -a password
```

*For celery*
```
redis-cli -h 127.0.0.1 -p 6379 -n 0
```

### Take the number of tasks waiting in the celery queue
```
LLEN "celery"
```