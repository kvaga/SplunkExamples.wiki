### How to show ID and OperationName which have max Duration for this table
Given:
```sql
 ID, OperationName, Duration
 1, oper_x, 114
 2, oper_x, 117
 3, oper_c, 76
 4, oper_z, 87
 5, oper_c, 76
 6, oper_z, 128
```
Result:
```sql
ID, OperationName, Duration
2, oper_x, 117
3, oper_c, 76
6, oper_z, 128
```
Solution 1:
```sql
index="test" 
| eventstats max(Duration) as maxDuration by OperationName
| where maxDuration=Duration
| table ID,OperationName,Duration
```
Solution 2:
```sql
index="test"
|sort 0 - Duration
|dedup OperationName 
| table ID, OperationName, Duration
```

### Calculate exact duration of a global operation
Global operation consists of internal suboperations. We need to know a clear duration of global operation
Test set #1:
```sql
hash,globalOperation,T
ft2g6s4dr4,createAccount,123
j3j3455fsd,closeAccount,559
j34h4h345j,payment,632
95s93dfsdf,reversalPayment,979
dj4jskfi6v,createAccount,389
js53456fsd,closeAccount,1559
j34hrh3ffj,payment,4682
95s9345sdf,reversalPayment,4979
```
Test set #2:
```sql
hash,internalOperation,T
ft2g6s4dr4,mmt:oper1,12
ft2g6s4dr4,mmt:oper2,7
ft2g6s4dr4,mmt:oper3,6
ft2g6s4dr4,mmt:oper4,4
ft2g6s4dr4,mmt:oper5,3
j3j3455fsd,mmt:oper4,12
j3j3455fsd,mmt:oper5,33
j3j3455fsd,mmt:oper6,22
j3j3455fsd,mmt:oper7,65
j3j3455fsd,mmt:oper8,67
j3j3455fsd,mmt:oper9,73
j34h4h345j,mmt:qoper1,12
j34h4h345j,mmt:qoper2,332
j34h4h345j,mmt:qoper3,54
95s93dfsdf,qweper1,123
95s93dfsdf,qweper2,11
95s93dfsdf,qweper3,21
dj4jskfi6v,mmt:oper1,55
dj4jskfi6v,mmt:oper2,32
dj4jskfi6v,mmt:oper3,11
dj4jskfi6v,mmt:oper4,12
dj4jskfi6v,mmt:oper5,54
dj4jskfi6v,mmt:oper6,12
dj4jskfi6v,mmt:oper7,4
js53456fsd,mmt:oper4,12
js53456fsd,mmt:oper5,22
js53456fsd,mmt:oper6,25
95s9345sdf,qweper1,343
```
Query:
```sql
index=main
| where isnotnull(globalOperation)
| stats sum(T) as tGlobal by hash
| join type=left hash [ search index=main | where isnotnull(internalOperation)
| stats sum(T) as tInternal by hash ]
| eval duration_of_tGlobal=if(isnull(tGlobal-tInternal), tGlobal ,tGlobal -tInternal)
| fields hash tGlobal tInternal duration_of_tGlobal
```
Result:
```sql
hash         tGlobal  tInternal duration_of_tGlobal
95s9345sdf	4979	343	4636
95s93dfsdf	979	155	824
dj4jskfi6v	389	180	209
ft2g6s4dr4	123	32	91
j34h4h345j	632	398	234
j34hrh3ffj	4682	 	4682
j3j3455fsd	559	272	287
js53456fsd	1559	59	1500
```

### Search max delay between events
```sql
 ...
 | streamstats current=t window=2 range(_time) AS duration BY host 
 | stats min(duration) AS Min max(duration) AS Max avg(duration) AS Avg BY host
```