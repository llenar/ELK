
## Задание 1. Elasticsearch
Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный.

Приведите скриншот команды 'curl -X GET 'localhost:9200/_cluster/health?pretty', сделанной на сервере с установленным Elasticsearch. Где будет виден нестандартный cluster_name.

## Ответ 1
<img width="977" height="286" alt="image" src="https://github.com/user-attachments/assets/53be7263-033d-4284-80d7-67741946ac5d" />

## Задание 2. Kibana
Установите и запустите Kibana.

Приведите скриншот интерфейса Kibana на странице http://<ip вашего сервера>:5601/app/dev_tools#/console, где будет выполнен запрос GET /_cluster/health?pretty.

## Ответ 2

<img width="1557" height="863" alt="image" src="https://github.com/user-attachments/assets/455b5e72-187d-45e2-b910-4e55896c2d78" />


## Задание 3. Logstash

Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch.

Приведите скриншот интерфейса Kibana, на котором видны логи Nginx.


## Задание 4. Filebeat.

Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat.

Приведите скриншот интерфейса Kibana, на котором видны логи Nginx, которые были отправлены через Filebeat.

## Ответ 4

<img width="1216" height="763" alt="image" src="https://github.com/user-attachments/assets/6c62be6d-b4a4-4ecb-9e01-17835efbe668" />


