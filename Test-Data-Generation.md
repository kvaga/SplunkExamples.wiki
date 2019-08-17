### Generate test data
```
| makeresults count=4 annotate=true 
|  eval hash=_time*random()%1000000
|  eval numberOfOper=random()%10
|  eval operName="operName" + numberOfOper
| eval T=random()%1000
| table hash operName T
```
### Collect test data into an index and add custom fields
```
...
| addinfo
| collect index=mysummary marker="summary_type=vpn, summary_span=3600, summary_method=bin, search_name=\"vpn starts and stops\""
``` 
* addinfo - command ensures that the search results contain fields that specify when the search was run to populate these particular index values.  
* marker - astring, usually of key-value pairs, to append to each event written out. Each key-value pair must be separated by a comma and a space.