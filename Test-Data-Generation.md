### Generate test data
```
| makeresults count=4 annotate=true 
|  eval hash=_time*random()%1000000
|  eval numberOfOper=random()%10
|  eval operName="operName" + numberOfOper
| eval T=random()%1000
| table hash operName T
```