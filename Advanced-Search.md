### How to show ID and OperationName which have max Duration for this table
```bash
Given:
 ID, OperationName, Duration
 1, oper_x, 114
 2, oper_x, 117
 3, oper_c, 76
 4, oper_z, 87
 5, oper_c, 76
 6, oper_z, 128
```
Result:
```bash
ID, OperationName, Duration
2, oper_x, 117
3, oper_c, 76
6, oper_z, 128
```
Solution:
```bash
index="test" 
| eventstats max(Duration) as maxDuration by OperationName
| where maxDuration=Duration
| table ID,OperationName,Duration
```
