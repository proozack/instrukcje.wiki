chgrp 1000 /resources/elastic/
chmod g+rwx /resources/elastic/

docker run --name es01-test --net elastic -p 9200:9200 -p 127.0.0.1:9300:9300 -e "discovery.type=single-node" -v /resources/elastic:/usr/share/elasticsearch/data  docker.elastic.co/elasticsearch/elasticsearch:7.16.2

chmod -R g+rwx /resources/kibana
chgrp -R 1000 /resources/kibana

docker run --name kib01-test --net elastic -p 7021:5601 -e "ELASTICSEARCH_HOSTS=http://es01-test:9200" -v /resources/kibana/data:/usr/share/kibana/data docker.elastic.co/kibana/kibana:7.16.2


chmod -R g+rwx /resources/logstash/
chgrp -R 1000 /resources/logstash/

docker run --rm -it --name=logstash -p 12101:12101 --user=root -v /resources/logstash/pipeline/:/usr/share/logstash/pipeline/ -v /resources/logstash/settings/logstash.yml:/usr/share/logstash/config/logstash.yml -v logstash-queue:/usr/share/logstash/data/queue docker.elastic.co/logstash/logstash:7.16.2
-- 5044:5044

