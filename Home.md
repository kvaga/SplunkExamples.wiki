Welcome to the SplunkExamples wiki!
### Перечитать файлы splunkforwsrder'ом
Recommended : reindex just one file : change the crc of the file.
edit the file, add a first line, by example a comment." # splunk reindex".
The tailing processor will compare the CRC of the first 256 chars of the file with the list he maintains, and will detect the file as a new one, and index it.

variant : if you are already using the option crcSalt=, then the path+filename is used on the crc calculation. Then you just need to rename the file, or move it.

Big guns : reset the forwarder for all logs, blow the fishbucket index that contain the position for each monitored files. Beware all will be reindexed.
 ./splunk stop ./splunk clean eventdata -index _fishbucket 

### Установка SplunkForwarder
```bash
cd /opt
mkdir splunk && cd splunk
scp logreader@cluster_server_host:/opt/splunkforwarder-7.1.0-2e75b3406c5b-Linux-x86_64.tgz .
tar xzvf splunkforwarder-*.tgz
cd splunkforwarder/bin
./splunk start
```

### Удаленный рестарт всех 
```bash
for server in hostname1 hostname2 hostname3; 
do echo server=$server; 
curl -k -u admin:admin -XPOST https://$i:8089/services/server/control/restart; 
done;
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
```bash
splunk search "index=_internal earliest=09/14/2015:23:59:00 latest=09/16/2015:01:00:00 " -output rawdata -maxout 200000 > c:/test123.dmp 
```

### Смена пароля на форвардерах
```bash
vi /opt/splunk/splunkforwarder/etc/passwd
```
заменяем содержимое на данные с другого сервера, для которого известны логин\пароль.
Обязательно делаем рестарт
```bash
/opt/splunk/splunkforwarder/bin/splunk restart
```

### Зависимость панелей от токенов
Наложим условие, что если значение поле lat (широта) будет пустым, то токена не будет, а если значение присутствует, то зададим токену какое-нибудь значение. 
```bash
  <search id="map_search">    
    <query>
      | makeresults | eval ipaddr="$ipaddr$" | iplocation ipaddr
    </query>
    <progress>
      <condition match='$result.lat$!=""'>
        <set token="show_map">true</set>
      </condition>
      <condition>
        <unset token="show_map"></unset>
      </condition>
    </progress>
  </search>
```
А далее устанавливаем зависимость панели с картой от этого токена. 
``` bash
    <panel depends="$show_map$">
      <map>
        <title>The map shows up if geostats can determine lat and lon</title>
        <search base="map_search">
          <query>geostats count by ipaddr</query>
        </search>
      </map>
    </panel>
```
### Удаленная перезагрузка SF
```bash
for i in serverNameListDelimeteredBySpace; do echo serverName=$i; curl -k -u admin:changeme -XPOST https://$i:8089/services/server/control/restart; done;
```

### Удаленное изменение deployment сервера на SF
```bash
for i in serverNameListDelimeteredBySpace; do echo serverName=$i; curl -k -u admin:changeme https://$i:8089/services/deployment/client/target-broker:deploymentServer/ -d targetUri=deploymentServerName.domain:8089; done;
```
или более правильно так:
```bash
targetSeploymentServerNameURI=deploymentServerName.domain:8089
forwarderDeploymentURI=/services/deployment/client/config/
serverNameListDelimeteredBySpace=host1:8089 host2:8089 host3:8089
loginPassword=admin:changeme

for i in $serverNameListDelimeteredBySpace; 
	do echo serverName=$i; 
	curl -k -u $loginPassword https://$i$forwarderDeploymentURI -d targetUri=$targetSeploymentServerNameURI;
done;
```
после выполнения данной команды требуется обязательная перезагрузка SF (см. выше)

## Проблемы
В случае возникновения проблем вида:
```
INFO  HealthChangeReporter - feature="BatchReader-0" indicator="data_out_rate" previous_color=yellow color=red due_to_threshold_value=2 measured_value=2 reason="The monitor input cannot produce data because splunkd's processing queues are full.  This will be caused by inadequate indexing or forwarding rate, or a sudden burst of incoming data."
```
необходимо выполнить следующее:
на сервере Splunk:
```
\etc\system\local\inputs.conf 
[splunktcp://9997]
queueSize = 10MB #<-- 
```
На форвардерах:
```
\etc\system\local\server.conf
[queue=parsingQueue]
maxSize = 30MB #<--
```

Расширенное логирование для splunkd.log:
```
./splunk set log-level FileClassifierManager -level DEBUG
./splunk set log-level FileClassifier -level DEBUG
./splunk set log-level WatchedFile -level DEBUG
./splunk set log-level TailingProcessor -level DEBUG
./splunk set log-level TailReader -level DEBUG
```

Troubleshooting:
1. Если встречаем проблемы вида
```
05-22-2019 12:39:55.301 +0300 WARN  FileClassifierManager - The file '/mnt/ontib-008/tmp/UKO52/cod99_calc.2019-05-08_17.log' is invalid. Reason: binary
```
то необходимо поправить props.conf следующим образом:
```
# vi /opt/splunkforwarder/etc/system/local/props.conf
[cod99]
CHARSET=AUTO
NO_BINARY_CHECK=true
```
где cod99 - это sourcetype из файла inputs.conf


1) Export the logs with incorrect sourcetype so you have the raw, original logs:

 splunk search "index=myindex sourcetype=wrong_source_type" -maxour 0 > raw.logs
2) Delete the logs with incorrect sourcetype. You have to add the delete role to your account before doing this:

 index=myindex sourcetype=wrong_source_type | delete


Sorry to resurrect an old post but I'm hoping that my comment/query will prompt an expert to advise me on the same subject rather than reasking the same question in a new post.

Would it not be possible, disk space permitting, to read the data from the original source and re-index it to a new index?

I.e.

 index=original_index sourcetype=original_sourcetype host=xyz | collect index=new_index sourcetype=new_sourcetype host=xyz

### Delete EVERYTHING in an index, you need to use the clean command from the command line.
```
splunk clean eventdata -index  <`indexname`>
```
see Remove indexed data from Splunk for more detail

### Delete specific events
you need to add the "can_delete" roll to your account, search for the data to delete and then pipe to the delete command. For example from the search bar of your browser to delete < mydata> older than a year :-
```
index=main sourcetype=<mydata>  latest=-1y  ` | delete`
```
### Automatically delete data in an index older than an age
you need to set the frozenTimePeriodInSecs attribute in indexes.conf. eg. to set the default to delete data after 1 year use :-
```
[default] frozenTimePeriodInSecs = 31536000
```
see Set a retirement and archiving policy for more detail

