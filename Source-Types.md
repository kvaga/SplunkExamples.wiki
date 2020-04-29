### Java Core Dumps (IBM)
etc/apps/<app_name>local/props.conf
```bash
[java_core_dump]
BREAK_ONLY_BEFORE = ^NULL
BREAK_ONLY_BEFORE_DATE = 
DATETIME_CONFIG = CURRENT
LINE_BREAKER = ^NULL
MAX_EVENTS = 
NO_BINARY_CHECK = true
TRUNCATE = 0
category = Custom
disabled = false
pulldown_type = true
```
etc/apps/<app_name>/local/props.conf
```bash
[java_core_dump]
EXTRACT-java_core_dump = 3XMTHREADINFO\s+\"(?<thread_name>.*)\".*state:(?<thread_state>\w+).*([\r\n].*)+.*3XMCPUTIME\s+CPU usage total: (?<thread_cpu_total_secs>.*)\ssecs,.*([\r\n].*)+3XMHEAPALLOC\s+Heap bytes allocated since last GC cycle=(?<thread_heap_bytes_acclocated>\d+)\s
```
etc/system/local/limits.conf
```bash
[rex]
match_limit = 10000000
```