The engine have some general functions storen in `global`.

# Console outputs
All these output methods are outputing into the console as well as into the logfile `"./logs/nosGa.log"`.
### global.log(...)
Is printing the arguments into the console with `[INFO] ` in front of it.
It should be used to output basic infos.

### global.warn(...)
Is acting like `global.log()` but sets `[WARN] ` in front of it.
It should be used to output warnings.

### global.error(...)
Is acting like `global.log()` but sets `[ERROR] ` in front of it.
It should be used to output errors.

### global.slog(t)
Is printig `t` serialized into the console.

### global.fatal(...)
Is closing the engine after printing the arguments into the console with `[FATAL] ` in front of it.

### cprint(...)
Is a global function to print into the console.
Can be usefull to debug independent libraries

### global.print(...)
Is acting like `global.log()` but sets nothing in front of it.
This function should only be use for "low level" console outputs like the LUA console.