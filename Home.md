Welcome to the SplunkExamples wiki!
### Установка SplunkForwarder
```bash
cd /opt
mkdir splunk && cd splunk
scp logreader@cluster_server_host:/opt/splunkforwarder-7.1.0-2e75b3406c5b-Linux-x86_64.tgz .
tar xzvf splunkforwarder-*.tgz
cd splunkforwarder/bin
./splunk start
```

### Включение SplunkForwarder в существующий Cluster
Для примера, имя головы сервера-кластера: cluster_server_host. Выполненяем в shell из под пользователя с правами на чтение логов – чаще всего это logreader или владелец 

```bash
./splunk add forward-server cluster_server_host.domain.ru:9997
./splunk set deploy-poll cluster_server_host.domain.ru:8089
./splunk restart
./splunk list forward-server
```

### Применение новых настроек кластера ко всем форвардерам
```bash
splunk reload deploy-server
```
### CLI dump data
CLI output command example
This CLI example takes events from the _internal index that occur within the time range specified by the search string and outputs 200,000 of them in raw data format to the file test123.dmp.
```
splunk search "index=_internal earliest=09/14/2015:23:59:00 latest=09/16/2015:01:00:00 " -output rawdata -maxout 200000 > c:/test123.dmp 
```

### Смена пароля на форвардерах
```
vi /opt/splunk/splunkforwarder/etc/passwd
```
заменяем содержимое на данные с другого сервера, для которого известны логин\пароль.
Обязательно делаем рестарт
```
/opt/splunk/splunkforwarder/bin/splunk restart
```