## Running the Convolution Test Benchmark
### Compiling

* With GCC 10.3:
```
CC=/opt/at14.0/bin/gcc CXX=/opt/at14.0/bin/g++ BAZEL_LINKLIBS=-l%:libstdc++.a bazel test --jobs 8 --test_output=all --cache_test_results=no //tensorflow/core/kernels:eigen_benchmark_cpu_test
```

* With GCC 8.3 (ltcden2-lp1)
```
bazel test --jobs 8 --test_output=all --cache_test_results=no //tensorflow/core/kernels:eigen_benchmark_cpu_test
```

### Running
```
./bazel-out/ppc-opt/bin/tensorflow/core/kernels/eigen_benchmark_cpu_test --benchmarks=_
```