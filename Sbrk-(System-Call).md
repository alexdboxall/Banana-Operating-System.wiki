Changes and/or returns the location of the process' system break by a certain number of bytes, allocating new memory if needed.

## Get current system break address
### Inputs
```
eax: 2
ebx: 0
ecx: nothing
edx: nothing
```

### Return Value
Returns the address of the system break.

## Increase or decrease the system break address
### Inputs
```
eax: 2
ebx: amount to increase or decrease the address by (negative values decrease the address)
ecx: nothing
edx: nothing
```

### Return Value
Returns the address of the system break if successful. If unsuccessful, returns -1.

### Remarks
If the value of ebx is greater than 67108864, the call will fail.