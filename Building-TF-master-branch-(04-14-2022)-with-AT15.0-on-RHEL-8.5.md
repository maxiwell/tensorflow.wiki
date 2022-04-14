# Preparing your environment

## Install Bazel 5.1

```bash
# Just to avoid some mistakes
$ ln -s /usr/bin/python3 ~/.local/bin/python

$ mkdir -p ~/devel/bazel51 && cd ~/devel/bazel51
$ wget https://releases.bazel.build/5.1.0/release/bazel-5.1.0-dist.zip
$ unzip bazel-5.1.0-dist.zip
$ ./compile.sh
$ ln -s ~/devel/bazel51/output/bazel ~/.local/bin/bazel
```

Check bazel:
```bash
$ bazel --version
bazel 5.1.0- (@non-git)
```

If this command doesn't work, check if your PATH has the `$HOME/.local/bin` path and if `java` is properly installed.

## Python requirements:

Creating a virtual environment

```bash
/opt/at15.0/bin/python3 -m venv ~/.venv/tensorflow
source ~/.venv/tensorflow/bin/activate
```

Just calling 'pip install' returns a lot of errors because some binaries are not found, like `powerpc64le-linux-gnu-ar`. So, to work around it, we can append the AT15 path on PATH.

```bash
PATH=/opt/at15.0/bin/:$PATH pip install --upgrade pip
PATH=/opt/at15.0/bin/:$PATH pip install --prefer-binary Cython wheel keras_preprocessing numpy~=1.19.5 packaging
```

# Cloning Tensorflow

```bash
# Clone the project
git clone https://github.com/tensorflow/tensorflow && cd tensorflow

# Creating the .tf_configure.bazelrc file (easy path: press Enter for all questions)
# IMPORTANT: Be sure you have the 'tensorflow' venv activated
./configure
```

# Building Tensorflow

### PIP Package:
```bash
# Building PIP Package (XNNPACK doesn't have ppc64le support):
PATH=/opt/at15.0/bin/:$PATH \
CC=/opt/at15.0/bin/gcc      \
CXX=/opt/at15.0/bin/g++     \
bazel build --jobs 48 --define tflite_with_xnnpack=false //tensorflow/tools/pip_package:build_pip_package
```

### All core/kernels tests
```bash
# Building and running all core/kernels tests:
PATH=/opt/at15.0/bin/:$PATH \
CC=/opt/at15.0/bin/gcc      \
CXX=/opt/at15.0/bin/g++     \
bazel test --jobs 48 --test_output=all --cache_test_results=no //tensorflow/core/kernels/...
```

### Eigen convolution benchmarks:
```bash
# Building and running eigen_benchmark_cpu_test:
PATH=/opt/at15.0/bin/:$PATH \
CC=/opt/at15.0/bin/gcc      \
CXX=/opt/at15.0/bin/g++     \
bazel build --jobs 48 //tensorflow/core/kernels:eigen_benchmark_cpu_test

# Running all convolution tests:
./bazel-bin/tensorflow/core/kernels/eigen_benchmark_cpu_test --benchmark_filter=_

# Running a specific test:
./bazel-bin/tensorflow/core/kernels/eigen_benchmark_cpu_test --benchmark_filter="SpatialConvolution, 4, 32, 56, 56, 64, 192, 3, 3"
```

# References:
* https://www.tensorflow.org/install/source