We have found two issues building Tensorflow with GCC 10.3 (AT14.0):
* Seg. Fault. when runs a unittest with `-mcpu=power10`
* Fail in the link phase using `ld.gold`

We are using `-O0`, `-g`, and `-mcpu=power10` to build all scenarios

### Seg. Fault. with mcpu=power10

This issue we got adding `-mcpu=power10`. 
```
CC=/opt/at14.0/bin/gcc CXX=/opt/at14.0/bin/g++ bazel build --jobs 24 --copt='-mcpu=power10' \
--copt="-O0" --copt="-g" //tensorflow/core/kernels:eigen_benchmark_cpu_test
```

The binary is built without errors, but the execution returns Seg. Fault. I ran this binary with GDB to get the backtrace (`displaced-stepping off` is necessary here because at14.0 gdb cannot disassemble all power10 instructions, thanks to Pedro Carvalho for this tip).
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

With `-mcpu=power8` over the same AT14.0 compiler, the binary runs properly. After some time analyzing both binaries (power8 and power10), I realized that power8 binary never calls `~FileSystemRegistryImpl` (#4 from backtrace log). Then, I added a breakpoint in the `tensorflow/core/platform/env.cc:135` (#5 from backtrace log) to get where this destructor was being called and I compared it with the power8 binary.




### Rellocation Error



 