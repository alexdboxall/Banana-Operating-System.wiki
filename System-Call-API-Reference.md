## Introduction to System Calls
System calls are the way user-space programs are able to access kernel services. System calls are performed though interrupt vector 0x60 (96), with the arguments stored in registers.

The following C function is provided in Banana's default libc to perform system calls.

```
#include "D:/Users/Alex/Desktop/Banana/kernel/sys/syscalls.hpp"

uint64_t SystemCall(size_t a, size_t b, size_t c, size_t d)
{
	volatile uint32_t resA;
	volatile uint32_t resD;

	asm volatile (
		"int $96"  :                //assembly
		"=d" (resD),                //output
		"=a" (resA) :                //output
		"a" (a),                 //input
		"b" (b),                     //input
		"c" (c),                     //input
		"d" (d) :                    //input
		"memory", "cc");            //clobbers

	uint64_t res = (uint64_t) resD;
	res <<= 32;
	res |= (uint64_t) resA;
	return res;
}
```

If libc is linked, the following can be used to access the system calls.

```
#include "D:/Users/Alex/Desktop/Banana/kernel/sys/syscalls.hpp"
extern uint64_t SystemCall(size_t a, size_t b, size_t c, size_t d)
```

The values a, b, c and d are arguments to the system call, and refer to registers eax, ebx, ecx and edx respectively. All other registers are not used by the system calls.

The return value is a 64 bit value is stored in edx:eax on 32 bit systems, or just eax on 64 bit systems. Note that other registers may have changed or may contain other return values, or garbage data.

## System Call
Below are links to details about each of the system calls.
* [Exit](Exit-(System-Call))
* [Sbrk](Sbrk-(System-Call))
* [Yield](Yield-(System-Call))