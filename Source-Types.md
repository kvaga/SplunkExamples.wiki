### Java Core Dumps (IBM)
local\props.conf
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
etc/system/local/limits.conf
```bash
[rex]
match_limit = 10000000
```