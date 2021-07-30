We have found two issues building Tensorflow with GCC 10.3 (AT14.0):
1. Seg. Fault. when runs a unittest with `-mcpu=power10`
2. Relocation Error in the link phase using `ld.gold`

We are using `-O0`, `-g`, and `-mcpu=power10` to build all scenarios

### 1. Seg. Fault. with mcpu=power10

We got this issue adding `-mcpu=power10` to build both the dynamic library `libtensorflow_framework.so` and the unittest `eigen_benchmark_cpu_test`. Tensorflow library is huge, with **551Mb**.

#### TL;DR;

* The Seg. Fault.  appears in the unittest execution (not in the build process)
* It doesn't happen with `-mcpu=power10 -mno-pcrel` nor with `-mcpu=power8`
* Our investigation didn't find any bad usage of R2 (PCREL) into Tensorflow library and unittest.
* The size of Tensorflow dynamic library maybe is an important thing here
* We couldn't reproduce this bug in a small scenario (maybe is it related to library size?)
* **clang 12.0 (same machine) does not reproduce this bug, the unittest runs without Seg. Fault**

#### Investigation

Bazel command to build the library and the unittest with `-mcpu=power10` flag:
```
CC=/opt/at14.0/bin/gcc CXX=/opt/at14.0/bin/g++ bazel build --jobs 24 --copt='-mcpu=power10' \
--copt="-O0" --copt="-g" //tensorflow/core/kernels:eigen_benchmark_cpu_test
```

The build finishes ok, but the execution returns Seg. Fault. I ran with GDB to get the backtrace (`set displaced-stepping off` is necessary here because `AT14.0/bin/gdb` cannot disassemble all power10 instructions):
```
/opt/at14.0/bin/gdb -q --args ./bazel-out/ppc-opt/bin/tensorflow/core/kernels/eigen_benchmark_cpu_test
Reading symbols from ./bazel-out/ppc-opt/bin/tensorflow/core/kernels/eigen_benchmark_cpu_test...
(gdb) set displaced-stepping off
(gdb) r
Starting program: .../eigen_benchmark_cpu_test 
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/opt/at14.0/lib64/power10/libthread_db.so.1".
Program received signal SIGSEGV, Segmentation fault.
(gdb) bt
#0  __memset_power8 () at ../sysdeps/powerpc/powerpc64/power8/memset.S:62
#1  0x00007ffff5bc9d84 in std::_Hashtable<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const, std::unique_ptr<tensorflow::FileSystem, std::default_delete<tensorflow::FileSystem> > >, std::allocator<std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const, std::unique_ptr<tensorflow::FileSystem, std::default_delete<tensorflow::FileSystem> > > >, std::__detail::_Select1st, std::equal_to<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::hash<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::__detail::_Mod_range_hashing, std::__detail::_Default_ranged_hash, std::__detail::_Prime_rehash_policy, std::__detail::_Hashtable_traits<true, false, true> >::clear (this=0x7fffffffed08)
    at /opt/at14.0/lib/gcc/powerpc64le-linux-gnu/10.2.1/../../../../include/c++/10.2.1/bits/hashtable.h:2031
#2  0x00007ffff5bc86f0 in std::_Hashtable<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const, std::unique_ptr<tensorflow::FileSystem, std::default_delete<tensorflow::FileSystem> > >, std::allocator<std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const, std::unique_ptr<tensorflow::FileSystem, std::default_delete<tensorflow::FileSystem> > > >, std::__detail::_Select1st, std::equal_to<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::hash<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::__detail::_Mod_range_hashing, std::__detail::_Default_ranged_hash, std::__detail::_Prime_rehash_policy, std::__detail::_Hashtable_traits<true, false, true> >::~_Hashtable (this=0x7fffffffed08, __in_chrg=<optimized out>)
    at /opt/at14.0/lib/gcc/powerpc64le-linux-gnu/10.2.1/../../../../include/c++/10.2.1/bits/hashtable.h:1387
#3  0x00007ffff5bc3290 in std::unordered_map<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >, std::unique_ptr<tensorflow::FileSystem, std::default_delete<tensorflow::FileSystem> >, std::hash<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::equal_to<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >, std::allocator<std::pair<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const, std::unique_ptr<tensorflow::FileSystem, std::default_delete<tensorflow::FileSystem> > > > >::~unordered_map (this=0x7fffffffed08, __in_chrg=<optimized out>)
    at /opt/at14.0/lib/gcc/powerpc64le-linux-gnu/10.2.1/../../../../include/c++/10.2.1/bits/unordered_map.h:102
#4  0x00007ffff5bd2f38 in tensorflow::FileSystemRegistryImpl::~FileSystemRegistryImpl (this=0x7fffffffecf0, __in_chrg=<optimized out>) at tensorflow/core/platform/env.cc:56
#5  0x00007ffff5bc3788 in tensorflow::Env::RegisterFileSystem(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, std::function<tensorflow::FileSystem* ()>) (this=0x10491eb0, scheme=..., factory=...) at tensorflow/core/platform/env.cc:135
#6  0x00007ffff5bb4618 in tensorflow::register_file_system::Register<tensorflow::PosixFileSystem>::Register (this=0x7ffff14125c8 <tensorflow::register_ff0>, env=0x10491eb0, scheme=..., 
    try_modular_filesystems=false) at ./tensorflow/core/platform/env.h:657
#7  0x00007ffff13e6b38 in __static_initialization_and_destruction_0 (__initialize_p=1, __priority=65535) at tensorflow/core/platform/default/env.cc:278
#8  0x00007ffff13e73a4 in _GLOBAL__sub_I_env.cc(void) () at tensorflow/core/platform/default/env.cc:337
#9  0x00007ffff7fb23ac in call_init (env=<optimized out>, argv=<optimized out>, argc=<optimized out>, l=<optimized out>) at dl-init.c:74
#10 _dl_init (main_map=0x7ffff7ff11d0, argc=<optimized out>, argv=0x7ffffffff0b8, env=0x7ffffffff0c8) at dl-init.c:121
#11 0x00007ffff7f9144c in _dl_start_user () from /opt/at14.0/lib64/ld64.so.2
```

With `-mcpu=power8` flag, the unittest runs without any errors even with the AT14.0. Likewise when using `-mcpu=power10 -mno-pcrel` (PC REL is discussed at the end of this section). So, what happens when `-mcpu=power10` is used?

After some time analyzing both binaries (power8 and power10), I realized that power8 binary never calls the destructor `~FileSystemRegistryImpl` (#4 from backtrace log). Then, I added a breakpoint in the `tensorflow/core/platform/env.cc:135` (#5 from backtrace log) to get the exact moment that the wrong path is taken.

The `disas` outputs below show the `bctrl` instr that jumps to the destructor, in case of `power10`, and to `tensorflow::register_file_system::Register`, in case of `power8` (the right path).

power10:
```
   0x00007ffff5bc36f0 <+0>:     mflr    r0
   0x00007ffff5bc36f4 <+4>:     std     r0,16(r1)
   0x00007ffff5bc36f8 <+8>:     std     r29,-24(r1)
   0x00007ffff5bc36fc <+12>:    std     r30,-16(r1)
   0x00007ffff5bc3700 <+16>:    std     r31,-8(r1)
   0x00007ffff5bc3704 <+20>:    stdu    r1,-144(r1)
   0x00007ffff5bc3708 <+24>:    mr      r31,r1
   0x00007ffff5bc370c <+28>:    std     r3,56(r31)
   0x00007ffff5bc3710 <+32>:    std     r4,48(r31)       <- r4 owns 'this' address
   0x00007ffff5bc3714 <+36>:    std     r5,40(r31)
   0x00007ffff5bc3718 <+40>:    std     r6,32(r31)
=> 0x00007ffff5bc371c <+44>:    ld      r9,-28688(r13)
   0x00007ffff5bc3720 <+48>:    std     r9,104(r31)
   0x00007ffff5bc3724 <+52>:    li      r9,0
   0x00007ffff5bc3728 <+56>:    ld      r9,48(r31)
   0x00007ffff5bc372c <+60>:    addi    r9,r9,8          <- Add 8 to find the first attribute of the object: file_system_registry_
   0x00007ffff5bc3730 <+64>:    mr      r3,r9            <- move to first argument
   0x00007ffff5bc3734 <+68>:    bl      0x7ffff63653c0 <00000000.plt_call._ZNKSt10unique_ptrIN10tensorflow18FileSystemRegistryESt14default_deleteIS1_EEptEv>
   0x00007ffff5bc3738 <+72>:    mr      r30,r3          <- return: r3 has 24 bytes more than r3 before the call
   0x00007ffff5bc373c <+76>:    ld      r9,0(r30)
   0x00007ffff5bc3740 <+80>:    addi    r9,r9,16
   0x00007ffff5bc3744 <+84>:    ld      r29,0(r9)
   0x00007ffff5bc3748 <+88>:    ld      r3,32(r31)
   0x00007ffff5bc374c <+92>:    bl      0x7ffff6365400 <00000000.plt_call._ZSt4moveIRSt8functionIFPN10tensorflow10FileSystemEvEEEONSt16remove_referenceIT_E4typeEOS8_>
   0x00007ffff5bc3750 <+96>:    mr      r10,r3
   0x00007ffff5bc3754 <+100>:   addi    r9,r31,72
   0x00007ffff5bc3758 <+104>:   mr      r4,r10
   0x00007ffff5bc375c <+108>:   mr      r3,r9
   0x00007ffff5bc3760 <+112>:   bl      0x7ffff6365420 <00000000.plt_call._ZNSt8functionIFPN10tensorflow10FileSystemEvEEC1EOS4_>
   0x00007ffff5bc3764 <+116>:   ld      r9,56(r31)
   0x00007ffff5bc3768 <+120>:   addi    r10,r31,72
   0x00007ffff5bc376c <+124>:   mr      r6,r10
   0x00007ffff5bc3770 <+128>:   ld      r5,40(r31)
   0x00007ffff5bc3774 <+132>:   mr      r4,r30
   0x00007ffff5bc3778 <+136>:   mr      r3,r9
   0x00007ffff5bc377c <+140>:   mr      r12,r29
   0x00007ffff5bc3780 <+144>:   mtctr   r12
   0x00007ffff5bc3784 <+148>:   bctrl

```

Power8:
```
   0x00007ffff5a8f5e8 <+0>:     addis   r2,r12,502    
   0x00007ffff5a8f5ec <+4>:     addi    r2,r2,-30184
   0x00007ffff5a8f5f0 <+8>:     mflr    r0
   0x00007ffff5a8f5f4 <+12>:    std     r0,16(r1)
   0x00007ffff5a8f5f8 <+16>:    std     r29,-24(r1)
   0x00007ffff5a8f5fc <+20>:    std     r30,-16(r1)
   0x00007ffff5a8f600 <+24>:    std     r31,-8(r1)
   0x00007ffff5a8f604 <+28>:    stdu    r1,-144(r1)
   0x00007ffff5a8f608 <+32>:    mr      r31,r1
   0x00007ffff5a8f60c <+36>:    std     r2,24(r1)
   0x00007ffff5a8f610 <+40>:    std     r3,56(r31)
   0x00007ffff5a8f614 <+44>:    std     r4,48(r31)         <- r4 owns 'this' address
   0x00007ffff5a8f618 <+48>:    std     r5,40(r31)
   0x00007ffff5a8f61c <+52>:    std     r6,32(r31)
=> 0x00007ffff5a8f620 <+56>:    ld      r9,-28688(r13)
   0x00007ffff5a8f624 <+60>:    std     r9,104(r31)
   0x00007ffff5a8f628 <+64>:    li      r9,0
   0x00007ffff5a8f62c <+68>:    ld      r9,48(r31)
   0x00007ffff5a8f630 <+72>:    addi    r9,r9,8            <- Add 8 to find the first attribute of the object: file_system_registry_
   0x00007ffff5a8f634 <+76>:    mr      r3,r9              <- move to first argument
   0x00007ffff5a8f638 <+80>:    bl      0x7ffff5f94240 <00000000.plt_call._ZNKSt10unique_ptrIN10tensorflow18FileSystemRegistryESt14default_deleteIS1_EEptEv>
   0x00007ffff5a8f63c <+84>:    ld      r2,24(r1)
   0x00007ffff5a8f640 <+88>:    mr      r30,r3             <- return: r3 has 24 bytes more than r3 before the call
   0x00007ffff5a8f644 <+92>:    ld      r9,0(r30)
   0x00007ffff5a8f648 <+96>:    addi    r9,r9,16
   0x00007ffff5a8f64c <+100>:   ld      r29,0(r9)
   0x00007ffff5a8f650 <+104>:   ld      r3,32(r31)
   0x00007ffff5a8f654 <+108>:   bl      0x7ffff5f94280 <00000000.plt_call._ZSt4moveIRSt8functionIFPN10tensorflow10FileSystemEvEEEONSt16remove_referenceIT_E4typeEOS8_>
   0x00007ffff5a8f658 <+112>:   ld      r2,24(r1)
   0x00007ffff5a8f65c <+116>:   mr      r10,r3
   0x00007ffff5a8f660 <+120>:   addi    r9,r31,72
   0x00007ffff5a8f664 <+124>:   mr      r4,r10
   0x00007ffff5a8f668 <+128>:   mr      r3,r9
   0x00007ffff5a8f66c <+132>:   bl      0x7ffff5f942a0 <00000000.plt_call._ZNSt8functionIFPN10tensorflow10FileSystemEvEEC1EOS4_>
   0x00007ffff5a8f670 <+136>:   ld      r2,24(r1)
   0x00007ffff5a8f674 <+140>:   ld      r9,56(r31)
   0x00007ffff5a8f678 <+144>:   addi    r10,r31,72
   0x00007ffff5a8f67c <+148>:   mr      r6,r10
   0x00007ffff5a8f680 <+152>:   ld      r5,40(r31)
   0x00007ffff5a8f684 <+156>:   mr      r4,r30
   0x00007ffff5a8f688 <+160>:   mr      r3,r9
   0x00007ffff5a8f68c <+164>:   mr      r12,r29
   0x00007ffff5a8f690 <+168>:   mtctr   r12
   0x00007ffff5a8f694 <+172>:   bctrl
```

The value in `r12` comes from:
```
bl      ... <00000000.plt_call._ZNKSt10unique_ptrIN10tensorflow18FileSystemRegistryESt14default_deleteIS1_EEptEv>

mr      r30,r3      <- Comparing r3 before and after the call, both power8 and power10 have 24 bytes more
ld      r9,0(r30)
addi    r9,r9,16
ld      r29,0(r9)
mr      r12,r29
```

If we inspect the value from `r9` after the `ld      r9,0(r30)`, we got an address that points to a valid address, in `power8`, and to `0x0 0x0`, in `power10`. After the `addi`, the `power8` finds the right address to jump with `bctrl`, and the `power10` finds the wrong address of `~FileSystemRegistryImpl` function.

Power10:
```
(gdb) x/2x $r9
0x7ffff79ca4c8 <_ZTVN10tensorflow22FileSystemRegistryImplE>:    0x00000000      0x00000000
(gdb) si
(gdb) x/2x $r9
0x7ffff79ca4d8 <_ZTVN10tensorflow22FileSystemRegistryImplE+16>: 0xf5bd2f00      0x00007fff

```

Power8:
```
(gdb) x/2x $r9
0x7ffff79ba4d8 <_ZTVN10tensorflow22FileSystemRegistryImplE+16>: 0xf5aa0bd8      0x00007fff
(gdb) si
(gdb) x/2x $r9
0x7ffff79ba4e8 <_ZTVN10tensorflow22FileSystemRegistryImplE+32>: 0xf5a8e878      0x00007fff
```

#### PC Rel

If we compare both `disas` dump, it's easy to see the lack of `r2` manipulation in `power10`. It happens because `power10` has a feature called `pcrel` that calculates addresses without `r2` help (forgive me for the simplification). So, talking with Tulio about this (from toolchain team), he suggested the GCC option `-mno-pcrel` to avoid this feature, and look at that: **it fixed the Seg. Fault!**

```
CC=/opt/at14.0/bin/gcc CXX=/opt/at14.0/bin/g++ bazel test --jobs 24 --copt='-mcpu=power10' \
--copt='-mno-pcrel' --copt="-O0" --copt="-g" //tensorflow/core/kernels:eigen_benchmark_cpu_test
```

`-mno-pcrel` did the address in `r9`  point to the correct address after the `ld      r9,0(r30)` (like `power8`).

We spent a lot of time searching for bad usage of R2 inside Tensorflow library and inside unittest binary, but we didn't find anything suspicious. 

#### Clang 12.0

I built this test with clang 12.0 to see what happens; I changed the `-fuse-ld` option because clang was using the ld program from `/usr/bin`, causing errors.
```
CC=/home/maxiwell/clang/bin/clang CXX=/home/maxiwell/clang/bin/clang bazel build --jobs 24 --copt='-mcpu=power10' \
--copt="-O0" --copt="-g" --linkopt='-fuse-ld=/opt/at14.0/bin/ld.gold' //tensorflow/core/kernels:eigen_benchmark_cpu_test
```

The build finishes properly and the unittest ran without any errors.

#### Watchpoint on the address with 0x0

I added a watchpoint on the address stored by R9 after `ld      r9,0(r30)`. ***Power10 with NO-PCREL*** and ***Power 8*** have identical addresses in R9 after this load instruction (see below).

* Power10

Running the binary compiled with `-mcpu=power10`, the address on R9 is `0x7ffff79ca4c8` and it has the value `0x00000000      0x00000000`. With  `watch *(void**)0x7ffff79ca4c8`, GDB didn't find anything that put `0x0` there. So, this address has `0x0` since the beginning of the execution. 

* Power10 with NO-PCREL

Running the binary compiled with `-mcpu=power10 -mno-pcrel`, the address on R9 is `0x7ffff79ba4d8` and it has the value `0x00007ffff5a91c94`. With `watch *(void**)0x7ffff79ba4d8`, GDB stopped into `elf_dynamic_do_Rela`:

```
Old value = <unreadable>
New value = (void *) 0x7ffff5a91c94
elf_dynamic_do_Rela (skip_ifunc=<optimized out>, lazy=<optimized out>, nrelative=<optimized out>, relsize=<optimized out>, reladdr=<optimized out>, map=<optimized out>) at do-rel.h:124
124     do-rel.h: No such file or directory.
```

* Power8

Running the binary compiled with `-mcpu=power8`, the address on R9 is `0x7ffff79ba4d8` and it has the value `0x7ffff5aa0d18`. With `watch *(void**)0x7ffff79ba4d8`, GDB stopped into `elf_dynamic_do_Rela`:
```
Old value = <unreadable>
New value = (void *) 0x7ffff5aa0d18
elf_dynamic_do_Rela (skip_ifunc=<optimized out>, lazy=<optimized out>, nrelative=<optimized out>, relsize=<optimized out>, reladdr=<optimized out>, map=<optimized out>) at do-rel.h:124
124     do-rel.h: No such file or directory.
```

Backtrace after hit the watchpoint:

```
(gdb) bt
#0  elf_dynamic_do_Rela (skip_ifunc=<optimized out>, lazy=<optimized out>, nrelative=<optimized out>, relsize=<optimized out>, reladdr=<optimized out>, map=<optimized out>) at do-rel.h:124
#1  _dl_relocate_object (l=0x7ffff7ff3430, scope=0x7ffff7ff37b8, reloc_mode=<optimized out>, consider_profiling=<optimized out>) at dl-reloc.c:274
#2  0x00007ffff7f95efc in dl_main (phdr=<optimized out>, phnum=<optimized out>, user_entry=<optimized out>, auxv=<optimized out>) at rtld.c:2345
#3  0x00007ffff7fc2ea8 in _dl_sysdep_start (start_argptr=<optimized out>, dl_main=0x7ffff7f93440 <dl_main>) at ../elf/dl-sysdep.c:252
#4  0x00007ffff7f924cc in _dl_start_final (arg=arg@entry=0x7ffffffff030, info=info@entry=0x7fffffffea80) at rtld.c:506
#5  0x00007ffff7f92844 in _dl_start (arg=0x7ffffffff030) at rtld.c:601
#6  0x00007ffff7f913f8 in _start () from /opt/at14.0/lib64/ld64.so.2
```

#### Some questions here:
* Why does R9 hold an address that points to 0x0000 0x0000 in power10 with PC Rel?
* Is the bug in the loader that put a wrong address in `0(r30)`?


### 2. Relocation Error with ld.gold

This is another kind of bug, where the link process fails with `gold` but runs ok with `bfd`. **Is this bug related to the size of Tensorflow library?** I don't know, I will add more information about it soon.



 