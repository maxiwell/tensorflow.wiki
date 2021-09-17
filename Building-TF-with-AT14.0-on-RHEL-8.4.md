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

Here we have a problem. The libc from AT14.0 is newer than libc from RHEL 8.4 system and all objects built with AT14.0 will use the libc from AT14.0.

```bash
$ /lib64/libc.so.6 --version
GNU C Library (GNU libc) stable release version 2.28.

$ ./at14.0/lib64/libc.so.6 --version
GNU C Library (GNU libc) stable release version 2.32.
```

At some point in the compilation process, TF calls python to generate some API files and we got the error `FAIL (ImportError: /lib64/libc.so.6: version 'GLIBC_2.32' not found)` because python is using the libc 2.28 and all TF objects were built with libc 2.32.

I tried many workarounds here:
* forcing TF to use only libc 2.28:

```bash
--linkopt='-Wl,--rpath=/lib64' --linkopt='-Wl,--dynamic-linker=/lib64/ld64.so.2'
```

* forcing TF to use only libc 2.32: 
```bash
--linkopt='-Wl,--rpath=/opt/at14.0/lib64' --linkopt='-Wl,--dynamic-linker=/opt/at14.0/lib64/ld64.so.2'
```

* set LD_LIBRARY_PATH before call the bazel: 

```bash
LD_LIBRARY_PATH=/opt/at14.0/lib64/:$LD_LIBRARY_PATH PATH=/opt/at14.0/bin/:$PATH ... bazel build
```

**All these attempts failed.**

As my last breath, I tried to wrapper the python call to use the dynamic linker from AT14.0 and... **IT WORKED**.

```bash
cat > $HOME/.local/bin/python <<EOL
#!/bin/bash
/opt/at14.0/lib64/ld64.so.2 --library-path /opt/at14.0/lib64 /usr/bin/python3 "\$@"
EOL

chmod +x $HOME/.local/bin/python
```

Check if the python wrap is called properly:
```bash
$ which python
~/.local/bin/python

$ python --version
```

Now, just install some python dependencies:

```bash
pip3 install -U --user Cython
pip3 install -U --user pip numpy wheel keras_preprocessing
```

# Building Tensorflow

```bash
# Clone the project
git clone https://github.com/tensorflow/tensorflow && cd tensorflow

# Use the v2.6.0 version
git checkout v2.6.0

# Creating the .tf_configure.bazelrc file (easy path: press Enter for all questions)
./configure
```

Before calling the bazel to build TF, it's important to explain some options:
* `PATH, CC and CXX:` environment variables to set the compiler version
* `TF_SYSTEM_LIBS`: list of third party dependencies that should use the system version instead; it's a workaround to build TF when the gold linker doesn't have the [Modra's patch](https://sourceware.org/pipermail/binutils/2021-August/117731.html) to fix relocation overflow (AT15-RC3 and newer have this patch).
* `PYTHON_BIN_PATH` and `--python_path`: set our python wrapper

```bash
PATH=/opt/at14.0/bin/:$PATH   \
CC=/opt/at14.0/bin/gcc        \
CXX=/opt/at14.0/bin/g++       \
bazel build --jobs 48         \
   --action_env TF_SYSTEM_LIBS="org_sqlite"                \
   --action_env PYTHON_BIN_PATH="$HOME/.local/bin/python"  \
   --python_path="$HOME/.local/bin/python"                 \
   //tensorflow/tools/pip_package:build_pip_package
```

# Installing Tensorflow in a Python VENV

```bash
# Creating the Python VENV
python3 -m venv ~/.venv/tensorflow
source ~/.venv/tensorflow/bin/activate
```

* Creating the PIP package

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
pip install --upgrade pip
pip install --prefer-binary /tmp/tensorflow_pkg/tensorflow-2.6.0-cp36-cp36m-linux_ppc64le.whl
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