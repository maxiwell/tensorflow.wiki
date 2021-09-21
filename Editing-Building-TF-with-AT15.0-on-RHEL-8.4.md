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

Creating a virtual environment just to build Tensorflow.

```bash
/opt/at15.0/bin/python3 -m venv ~/.venv/build-tf
source ~/.venv/build-tf/bin/activate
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

# Creating the .tf_configure.bazelrc file (easy path: press Enter for all questions but the first one)
# IMPORTANT: it's necessary to set /opt/at15.0/bin/python3 in the first question
./configure

# Building
PATH=/opt/at15.0/bin/:$PATH \
CC=/opt/at15.0/bin/gcc      \
CXX=/opt/at15.0/bin/g++     \
bazel build --jobs 48 //tensorflow/tools/pip_package:build_pip_package
```

# Installing Tensorflow in new Python VENV

* Creating the PIP Package to install Tensorflow

```bash
# from TF source dir after building the //tensorflow/tools/pip_package:build_pip_package
./bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg
```

* Fix some issues on RHEL 8.4

PIP will install some libs that use the `xlocale.h`, but it was [removed in glibc 2.26](https://sourceware.org/glibc/wiki/Release/2.26#Removal_of_.27xlocale.h.27). So, I made a symlink to workaround it.

```bash
sudo ln -s /usr/include/locale.h /usr/include/xlocale.h
```

* Installing PIP package

```bash
/opt/at15.0/bin/python3 -m venv ~/.venv/tensorflow
source ~/.venv/tensorflow/bin/activate
pip install --upgrade pip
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

# References:
* https://www.tensorflow.org/install/source