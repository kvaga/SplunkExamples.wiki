```
cbp_kafka_max_capacity_network_RequestMetrics_RequestsPerSec_Produce
<mbean domain="kafka.network" properties="type=RequestMetrics,name=RequestsPerSec,request=Produce"> 
<attribute name="OneMinuteRate" outputname="OneMinuteRate"/>
</mbean>

cbp_kafka_max_capacity_network_RequestMetrics_RequestsPerSec_FetchConsumer
<mbean domain="kafka.network" properties="type=RequestMetrics,name=RequestsPerSec,request=FetchConsumer"> 
<attribute name="OneMinuteRate" outputname="OneMinuteRate"/>
</mbean>

cbp_kafka_max_capacity_network_RequestMetrics_LocalTimeMs_Produce
<mbean domain="kafka.network" properties="type=RequestMetrics,name=LocalTimeMs,request=Produce"> 
<attribute name="99thPercentile" outputname="99thPercentile"/>
</mbean>

cbp_kafka_max_capacity_network_RequestMetrics_TotalTimeMs_Produce
<mbean domain="kafka.network" properties="type=RequestMetrics,name=TotalTimeMs,request=Produce"> 
<attribute name="99thPercentile" outputname="99thPercentile"/>
</mbean>

cbp_kafka_max_capacity_network_RequestMetrics_RemoteTimeMs_Produce
<mbean domain="kafka.network" properties="type=RequestMetrics,name=RemoteTimeMs,request=Produce"> 
<attribute name="99thPercentile" outputname="99thPercentile"/>
</mbean>
---------------------
cbp_kafka_max_capacity_server_BrokerTopicMetrics_MessagesInPerSec_jrn
<mbean domain="kafka.server" properties="type=BrokerTopicMetrics,name=MessagesInPerSec,topic=jrn"> 
<attribute name="OneMinuteRate" outputname="OneMinuteRate"/>
</mbean>

index="kafka_lt" sourcetype="jmx"
mbean_property_name=MessagesInPerSec
| eval OneMinuteRate=round(OneMinuteRate,1)
| eval metric=host+"_"+mbean_property_name
| timechart avg(OneMinuteRate) by  metric

cbp_kafka_max_capacity_server_BrokerTopicMetrics_TotalProduceRequestsPerSec_jrn
<mbean domain="kafka.server" properties="type=BrokerTopicMetrics,name=TotalProduceRequestsPerSec,topic=jrn"> 
<attribute name="OneMinuteRate" outputname="OneMinuteRate"/>
</mbean>
cbp_kafka_max_capacity_server_BrokerTopicMetrics_TotalFetchRequestsPerSec_jrn
<mbean domain="kafka.server" properties="type=BrokerTopicMetrics,name=TotalFetchRequestsPerSec,topic=jrn"> 
<attribute name="OneMinuteRate" outputname="OneMinuteRate"/>
</mbean>
index="kafka_lt" sourcetype="jmx"
mbean_property_name=Total*RequestsPerSec
| eval OneMinuteRate=round(OneMinuteRate,1)
| eval metric=host+"_"+mbean_property_name
| timechart avg(OneMinuteRate) by  metric

---------------------

cbp_kafka_max_capacity_network_RequestMetrics_RequestsPerSec_Produce|cbp_kafka_max_capacity_network_RequestMetrics_RequestsPerSec_FetchConsumer|cbp_kafka_max_capacity_network_RequestMetrics_LocalTimeMs_Produce|cbp_kafka_max_capacity_network_RequestMetrics_TotalTimeMs_Produce|cbp_kafka_max_capacity_network_RequestMetrics_RemoteTimeMs_Produce
---------------------
<mbean domain="kafka.network" properties="type=RequestMetrics,name=RequestsPerSec,request=Produce"> OneMinuteRate
<mbean domain="kafka.network" properties="type=RequestMetrics,name=RequestsPerSec,request=FetchConsumer"> OneMinuteRate
<mbean domain="kafka.network" properties="type=RequestMetrics,name=LocalTimeMs,request=Produce"> 99thPercentile
<mbean domain="kafka.network" properties="type=RequestMetrics,name=TotalTimeMs,request=Produce"> 99thPercentile
<mbean domain="kafka.network" properties="type=RequestMetrics,name=RemoteTimeMs,request=Produce"> 99thPercentile
---------------------

index="pprb_ts_usvit" sourcetype="jmx" mbean_property_name=RequestsPerSec
| eval OneMinuteRate=round(OneMinuteRate,1)
| eval metric=host+"_"+mbean_property_request
| timechart avg(OneMinuteRate) by  metric

index="pprb_ts_usvit" sourcetype="jmx" mbean_property_name=*TimeMs
| eval metric=host+"_"+mbean_property_name
| timechart avg(99thPercentile) by metric
```