# Preparing your environment

## Install Bazel

```bash
curl https://oplab9.parqtec.unicamp.br/pub/ppc64el/bazel/ubuntu_18.04/bazel_bin_ppc64le_3.7.2 --output bazel --insecure
chmod +x bazel && mv bazel ~/.local/bin/
```

Check bazel:
```bash
bazel --help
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
PATH=/opt/at15.0/bin/:$PATH pip install --prefer-binary Cython wheel keras_preprocessing numpy~=1.19.5 
```

# Building Tensorflow

```bash
# Clone the project
git clone https://github.com/tensorflow/tensorflow && cd tensorflow

# Use the v2.6.0 version
git checkout v2.6.0

# Creating the .tf_configure.bazelrc file (easy path: press Enter for all questions)
# IMPORTANT: Be sure you have the 'tensorflow' venv activated
./configure

# Building
PATH=/opt/at15.0/bin/:$PATH \
CC=/opt/at15.0/bin/gcc      \
CXX=/opt/at15.0/bin/g++     \
bazel build --jobs 48 //tensorflow/tools/pip_package:build_pip_package

# Creating the PIP Package 
./bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg
```

# Installing Tensorflow

* Fix some issues on RHEL 8.4

PIP will install some libs that use the `xlocale.h`, but it was [removed in glibc 2.26](https://sourceware.org/glibc/wiki/Release/2.26#Removal_of_.27xlocale.h.27). So, I made a symlink to work around it.

```bash
sudo ln -s /usr/include/locale.h /usr/include/xlocale.h
```

* Installing PIP package

```bash
# IMPORTANT: Be sure you have the 'tensorflow' venv activated
PATH=/opt/at15.0/bin/:$PATH pip install --prefer-binary /tmp/tensorflow_pkg/tensorflow-2.6.0-cp39-cp39-linux_ppc64le.whl
```

* Testing Tensorflow with a Python program

```python
#!/usr/bin/python3

import tensorflow as tf

# 2-D tensor `a`
# [[1, 2, 3],
#  [4, 5, 6]]
a = tf.constant([1, 2, 3, 4, 5, 6], shape=[2, 3]) 

# 2-D tensor `b`
# [[ 7,  8],
#  [ 9, 10],
#  [11, 12]]
b = tf.constant([7, 8, 9, 10, 11, 12], shape=[3, 2]) 

# `a` * `b`
# [[ 58,  64],
#  [139, 154]]
c = tf.matmul(a, b)

print(c)
```

Running:

```bash
(tensorflow) $ python3 matmul.py
tf.Tensor(
[[ 58  64]
 [139 154]], shape=(2, 2), dtype=int32)
``` 

You can use `perf` to check if a set of instructions were executed. The perf below shows all MMA Instructions that were used by `matmul.py` execution. 

```bash
(tensorflow) $ perf record python3 matmul.py
(tensorflow) $ PATH=/opt/at15.0/bin/:$PATH perf annotate -i perf.data | grep -E 'xxmf|xxmt|xxsetaccz|xvf|pmxvf|xvbf|pmxvbf|xvi|pmxvi'
  100.00 :   59a0750:        xxsetaccz a2           
    0.00 :   59a0754:        xxsetaccz a1                                                                                                                                                     
    0.00 :   59a0768:        xxsetaccz a0           
    0.00 :   59a076c:        xxsetaccz a3                                                                                                                                                     
    0.00 :   59a0780:        xxsetaccz a5
    0.00 :   59a0794:        xxsetaccz a6
    0.00 :   59a07bc:        xxsetaccz a7
    0.00 :   59a08a8:        xvf64gerpp a2,vs40,vs19
    0.00 :   59a08c8:        xvf64gerpp a2,vs42,vs19
    0.00 :   59a08d0:        xvf64gerpp a2,vs44,vs19
    0.00 :   59a08d8:        xvf64gerpp a2,vs32,vs19
    0.00 :   59a08e0:        xvf64gerpp a3,vs40,vs19
...
```

PS: `perf` uses `objdump` to disassembly the instructions and only `objdump 2.35+` can understand MMA instructions. That's why I put the PATH before `perf` (to use the right  `objdump` version instead of the system one).

# References:
* https://www.tensorflow.org/install/source