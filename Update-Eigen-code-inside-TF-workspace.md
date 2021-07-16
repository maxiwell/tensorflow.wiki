After building the TF code, bazel will generate some symlinks. You can find the Eigen code inside `bazel-tensorflow/external/eigen_archive/`, where `bazel-tensorflow` is a symlink that points to `~/.cache/bazel/` dirs. To update the Eigen code, you can use this command:
```
cp -r <path_to_eigen_code>/* <path_to_tf_code>/bazel-tensorflow/external/eigen_archive/
```

After that, you can build and run the TF tests again that your Eigen changes will be reflected.