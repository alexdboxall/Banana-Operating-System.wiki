Terminates the currently running thread. If this is the last running thread, the entire process will be terminated.

## Inputs
```
eax: 1
ebx: the return code
ecx: nothing
edx: nothing
```

## Return Value
Does not return if successful. Returns -1 on failure.
