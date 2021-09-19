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

## System Call Numbers
Each system call is given a number, which is passed into eax.

The following table lists all of the system calls and their numbers.

```
0	Yield
1	Exit
2	Sbrk
3	Write
4	Read
5	GetPID
6	GetCwd
7	SetCwd
8	Open
9	Close
10	OpenDir
11	ReadDir
12	SeekDir
13	TellDir
14	MakeDir
15	CloseDir
16	Seek
17	Tell
18	Size
19	Verify
20	Wait
21	Fork
22	Execve
23	Rmdir
24	Unlink
25	GetArgc
26	GetArgv
27	Realpath
28	TTYName
29	IsATTY
30	USleep
31	SizeFromFilename
32	Spawn
33	GetEnv
34	AppSettings
35	FormatDisk
36	SetDiskVolumeLabel
37	GetDiskVolumeLabel
38	SetFATAttrib
39	Panic
40	Shutdown
41	Pipe
42	GetUnixTime
43	LoadDLL
44	SetTime
45	Timezone
46	Eject
47	WSBE
48	GetRAMData
49	GetVGAPtr
50	RegisterSignal
51	Kill
52	RegistryGetTypeFromPath
53	RegistryReadExtent
54	RegistryPathToExtentLookup
55	RegistryEnterDirectory
56	RegistryGetNext
57	RegistryGetNameAndTypeFromExtent
58	RegistryOpen
59	RegistryClose
60	Truncate
61	SizeFromFilenameNoSymlink
62	Symlink
```