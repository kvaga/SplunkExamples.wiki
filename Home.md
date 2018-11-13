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