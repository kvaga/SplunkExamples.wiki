# SplunkForwarder
Проверка занятости\загруженности очередей
```
index="_internal" host="sbt-oabs-1105.vm.mos.cloud.sbrf.ru" "Metrics - group=Queue"
| eval percentQueueBusy=round(current_size_kb/max_size_kb*100, 1)
|table name percentQueueBusy
|sort - percentQueueBusy
| dedup name
```
Если parsingQueue переполнена, то можно добавить следующее в файл $SPLUNK/etc/system/local/server.conf
```
 [queue=parsingQueue]
 maxSize = 10MB
```