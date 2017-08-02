# LLDB sources:
http://opensource.apple.com/tarballs/lldb/

# LLDB.py implementation:
`/Applications/Xcode7.app/Contents/SharedFrameworks/LLDB.framework/Versions/A/Resources/Python/lldb/__init__.py`

```python
def connect_command(debugger, command, result, internal_dict):  
    dbg = lldb.target.GetDebugger()
    dbg.EnableLog('lldb', ['state', 'object', 'dyld'])
```

Also:
```C
/*
 * Startup script passed to lldb.
 * To see how xcode interacts with lldb, put this into .lldbinit:
 * log enable -v -f /Users/vargaz/lldb.log lldb all
 * log enable -v -f /Users/vargaz/gdb-remote.log gdb-remote all
 */
```
from `lldb_private::ListLogCategories()`
```
"Logging categories for 'lldb':\n"
 "  all - turn on all available logging categories\n"
 "  api - enable logging of API calls and return values\n"
 "  break - log breakpoints\n"
 "  commands - log command argument parsing\n"
 "  communication - log communication activities\n"
 "  connection - log connection details\n"
 "  default - enable the default set of logging categories for liblldb\n"
 "  dyld - log shared library related activities\n"
 "  events - log broadcaster, listener and event queue activities\n"
 "  expr - log expressions\n"
 "  host - log host activities\n"
 "  mmap - log mmap related activities\n"
 "  module - log module activities such as when modules are created, detroyed, replaced, and more\n"
 "  object - log object construction/destruction for important objects\n"
 "  os - log OperatingSystem plugin related activities\n"
 "  platform - log platform events and activities\n"
 "  process - log process events and activities\n"
 "  script - log events about the script interpreter\n"
 "  state - log private and public process state changes\n"
 "  step - log step related activities\n"
 "  symbol - log symbol related issues and warnings\n"
 "  target - log target events and activities\n"
 "  thread - log thread events and activities\n"
 "  types - log type system related activities\n"
 "  unwind - log stack unwind activities\n"
 "  verbose - enable verbose logging\n"
 "  watch - log watchpoint related activities\n"
```

# Device info

https://github.com/imkira/mobiledevice

```
mobiledevice list_device_props | xargs -L1 mobiledevice get_device_prop
```

# Usage of MobileDevice framework
https://github.com/mountainstorm/MobileDevice

# All values of AMDeviceCopyValue

https://github.com/imkira/mobiledevice

`mobiledevice list_device_props`
