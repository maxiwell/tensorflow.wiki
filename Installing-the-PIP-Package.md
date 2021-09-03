After building the Tensorflow, you can generate and install the `pip` package in a Python VENV. I used the Tensorflow `v2.5.1` in this test.

## Python VENV

```bash
python3 -m venv ~/.venv/tensorflow
source ~/.venv/tensorflow/bin/activate
```

## Generating the PIP package

```bash
# from TF source dir after building the //tensorflow/tools/pip_package:build_pip_package
./bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg
```
## Installing the PIP Package

PIP will install some libs that use the `xlocale.h`, but it was [removed in glibc 2.26](https://sourceware.org/glibc/wiki/Release/2.26#Removal_of_.27xlocale.h.27). So, I made a symlink to solve this issue.

```bash
sudo ln -s /usr/include/locale.h /usr/include/xlocale.h

pip install --upgrade pip
pip install --prefer-binary /tmp/tensorflow_pkg/tensorflow-2.5.1-cp36-cp36m-linux_ppc64le.whl
```

## Write a Python program

Save the code below as `matmul.py`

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

And running:

```bash
(tensorflow) maxiwell@rain6p1:tensorflow$ python3 matmul.py
tf.Tensor(
[[ 58  64]
 [139 154]], shape=(2, 2), dtype=int32)
``` 


## References:
* https://www.tensorflow.org/install/source
