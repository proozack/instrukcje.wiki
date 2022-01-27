docker run \
    -p 9090:9090 \
    -v /resources/prometheus:/etc/prometheus \
    --restart unless-stopped \
    prom/prometheus
