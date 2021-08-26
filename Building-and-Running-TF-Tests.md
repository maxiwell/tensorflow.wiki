## Install Bazel in your home

```
curl https://oplab9.parqtec.unicamp.br/pub/ppc64el/bazel/ubuntu_18.04/bazel_bin_ppc64le_3.7.2 --output bazel --insecure
chmod +x bazel && mv bazel ~/.local/bin/
```

Check if the bazel is working:
```
bazel --help
```

If this command doesn't work, check if your PATH has the `~/.local/bin` path and if `java` is properly installed.

## Build the whole Tensorflow
* Configure the TF env:
```
./configure
```
* Python requirements:
```
pip3 install -U --user Cython
pip3 install -U --user pip numpy wheel keras_preprocessing
ln -s /usr/bin/python3 ~/.local/bin/python
```
* Compiling:
```
bazel build --jobs 8 //tensorflow/tools/pip_package:build_pip_package
```

* Compiling with AT:

Prepend CC, CXX, and some additional libs before `bazel` command, e.g:
```
CC=/opt/at14.0/bin/gcc CXX=/opt/at14.0/bin/g++ BAZEL_LINKLIBS=-l%:libstdc++.a \
bazel build --jobs 8 //tensorflow/tools/pip_package:build_pip_package
```

## Running the Convolution Test
### Performance Benchmark
**Compiling**

* With GCC from the system:
```
bazel test --jobs 8 --test_output=all --cache_test_results=no \
//tensorflow/core/kernels:eigen_benchmark_cpu_test
```

* With AT14.0 (GCC 10.3):
```
CC=/opt/at14.0/bin/gcc CXX=/opt/at14.0/bin/g++ BAZEL_LINKLIBS=-l%:libstdc++.a \
bazel test --jobs 8 --test_output=all --cache_test_results=no \
//tensorflow/core/kernels:eigen_benchmark_cpu_test
```

**Running**
```
./bazel-out/ppc-opt/bin/tensorflow/core/kernels/eigen_benchmark_cpu_test --benchmarks=_
```

### Correctness Testsuite
**Compiling and Running**
```
bazel test --jobs 8 --test_output=all --cache_test_results=no \
//tensorflow/core/kernels:eigen_spatial_convolutions_test
```

### Update Eigen Code

Sometimes, we need to update the Eigen code and build/run the unittest again.
This page shows where TF put the Eigen code and how to update it:
https://github.com/maxiwell/tensorflow/wiki/Update-Eigen-code-inside-TF-workspace


## References:
* https://www.tensorflow.org/install/source
