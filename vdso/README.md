
## vDSO - Virtual Dynamic Shared Object

Certain syscalls, like getting the current time, take more time than they should
because of syscall overhead. vDSO was introduced to allow processes to call
functions provided by the kernel for these syscalls vs actually making the
syscalls themselves. The kernel does this by mapping in a "virtual" DSO that
provides a number of symbols for functions that return these values. libc
implementations of these syscalls can then call these functions instead if they
are available.

Let's explore!

First let's just create a super simple C program and compile it:

```
vim main.c
```

```c
int main() { return 0; }
```

```
gcc -o main main.c
```

We can see it has linked against three shared object files:

```
ldd main
	linux-vdso.so.1 (0x00007f63cc47b000)
	libc.so.6 => /usr/lib/libc.so.6 (0x00007f63cc200000)
	/lib64/ld-linux-x86-64.so.2 => /usr/lib64/ld-linux-x86-64.so.2 (0x00007f63cc47d000)
```

The `libc.so.6` and `ld-linux-x86-64.so.2` are both mapped to files on disk but
`linux-vdso.so.1` is not an actual file on disk. It is mapped into the process's
memory at runtime.

I want to inspect the shared object file for vDSO so let's read it from memory.
Since it is mapped into all processes we can just read it from our shell
process. First let's see where it is in memory:

```
cat /proc/$$/maps | grep vdso
7f36fe1b8000-7f36fe1ba000 r-xp 00000000 00:00 0                          [vdso]
```

We can then use dd to copy the bytes in that range:

```
dd if=/proc/$$/mem of=./linux-vdso.so.1 bs=1 count=8192 skip=139874168176640
```

Now this is an ELF dynamic shared object like any other:

```
file linux-vdso.so.1
```

We can list the symbols it contains:

```
readelf -Ws linux-vdso.so.1

Symbol table '.dynsym' contains 15 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND
     1: 0000000000000b60  1318 FUNC    WEAK   DEFAULT   12 clock_gettime@@LINUX_2.6
     2: 0000000000000840   750 FUNC    GLOBAL DEFAULT   12 __vdso_gettimeofday@@LINUX_2.6
     3: 0000000000001090   111 FUNC    WEAK   DEFAULT   12 clock_getres@@LINUX_2.6
     4: 0000000000001090   111 FUNC    GLOBAL DEFAULT   12 __vdso_clock_getres@@LINUX_2.6
     5: 0000000000000840   750 FUNC    WEAK   DEFAULT   12 gettimeofday@@LINUX_2.6
     6: 0000000000000b30    43 FUNC    GLOBAL DEFAULT   12 __vdso_time@@LINUX_2.6
     7: 0000000000001650   157 FUNC    GLOBAL DEFAULT   12 __vdso_sgx_enter_enclave@@LINUX_2.6
     8: 0000000000001140   907 FUNC    GLOBAL DEFAULT   12 __vdso_getrandom@@LINUX_2.6
     9: 0000000000000b30    43 FUNC    WEAK   DEFAULT   12 time@@LINUX_2.6
    10: 0000000000000b60  1318 FUNC    GLOBAL DEFAULT   12 __vdso_clock_gettime@@LINUX_2.6
    11: 0000000000000000     0 OBJECT  GLOBAL DEFAULT  ABS LINUX_2.6
    12: 0000000000001100    43 FUNC    GLOBAL DEFAULT   12 __vdso_getcpu@@LINUX_2.6
    13: 0000000000001100    43 FUNC    WEAK   DEFAULT   12 getcpu@@LINUX_2.6
    14: 0000000000001140   907 FUNC    WEAK   DEFAULT   12 getrandom@@LINUX_2.6
```

We can even load this into ghidra and decopile the code to see how these
functions are implemented.

```
ghidra $PWD/VDSO.gpr
```
