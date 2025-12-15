## Overview

By default, DeviceBox container is unable to run on RHEL/Rocky/Alma distributions due to SELinux.
To solve the issue and still be compatible with SELinux without turning it off (which is a BAD IDEA), DeviceBox comes with an SELinux policy which should be applied on the host to solve the issue. See the `selinux` directory for specific instructions.

## Problem

When running DeviceBox on a system with default SELinux configuration, the emulator inside DeviceBox will crash with a Segmentation Fault.
The following error message will appear in the output of `ausearch -m avc -ts recent`:

```
time->Day Mon 11 11:11:11 2025
type=PROCTITLE msg=audit(1765777154.589:1006): proctitle=2F6F70742F616E64726F69642D73646B2F656D756C61746F722F71656D752F6C696E75782D7838365F36342F71656D752D73797374656D2D7838365F3634002D61766400746573745F646576696365002D6E6F2D617564696F002D6E6F2D626F6F742D616E696D002D6770750073776966747368616465725F696E6469726563
type=SYSCALL msg=audit(1765777154.589:1006): arch=c000003e syscall=10 success=no exit=-13 a0=55838c237000 a1=1000 a2=5 a3=55838ca19400 items=0 ppid=11296 pid=11436 auid=4294967295 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=pts0 ses=4294967295 comm="qemu-system-x86" exe="/opt/android-sdk/emulator/qemu/linux-x86_64/qemu-system-x86_64" subj=system_u:system_r:spc_t:s0 key=(null)
type=AVC msg=audit(1765777154.589:1006): avc:  denied  { execheap } for  pid=11436 comm="qemu-system-x86" scontext=system_u:system_r:spc_t:s0 tcontext=system_u:system_r:spc_t:s0 tclass=process permissive=0
```

The message implies that the executable file at `/opt/android-sdk/emulator/qemu/linux-x86_64/qemu-system-x86_64` which is located in the DeviceBox container is not allowed to use the `execheap` system call.


## Solution

The supplied SELinux policy file located in the `selinux` directory solves the issue by allowing a process with a context of `spc_t` use the `execheap` system call.

Bellow is the content of the `devicebox_heap.te` file with the new SELinux policy:

```te
module devicebox_heap 1.0;

require {
    type spc_t;
    class process execheap;
}

# Allow privileged containers to execute code on the heap
allow spc_t self:process execheap;
```
