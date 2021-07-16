## Initial setup for miniconda and open-ce

I got these steps from Gordun Fossum's cookbook (it's a short version):

```bash
cd $HOME

# install Miniconda
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-ppc64le.sh
chmod +x Miniconda3-latest-Linux-ppc64le.sh

# I kept all default values
./Miniconda3-latest-Linux-ppc64le.sh 

# configure the .bashrc and other things
miniconda3/bin/conda init

# install packages
conda install numpy ninja pyyaml setuptools cmake cffi typing_extensions future six requests dataclasses
conda install -c open-ce open-ce-builder
git clone http://github.com/open-ce/open-ce

# building command (it will take a long time)
open-ce-builder build env \
    --conda_build_configs ./open-ce/envs/conda_build_config.yaml \
    --python_versions 3.7 \
    --build_type cpu ./open-ce/envs/tensorflow-env.yaml

```

## Run the conda debug environment

open-ce always removes the source code and repositories when the build finishes. A good way to access the source code is using the `conda debug` environment, then you can change some files or run unittests. The steps below give us a workspace with TF repository. Jason Furmanek helped me a lot to find these commands.

```bash
cd $HOME

cd tensorflow-feedstock/recipe/
conda debug . -m ../../open-ce/envs/conda_build_config.yaml \
    -m ../config/conda_build_config.yaml  \
    --variants="{'build_type': 'cpu', 'tensorflow_select_version': '1.0'}" \
    --output-id "tensorflow-base*py36*" \
    -c $HOME/condabuild
```

You will get a message like that in the end:
```
################################################################################
Test environment created for debugging.  To enter a debugging environment:

cd /home/maxiwell/miniconda3/conda-bld/debug_1626444904316/work && source /home/maxiwell/miniconda3/conda-bld/debug_1626444904316/work/build_env_setup.sh

To run your tests, you might want to start with running the conda_test_runner.sh file.
################################################################################

```
Now you can jump to `work` folder and do what you need there:
```
cd /home/maxiwell/miniconda3/conda-bld/debug_1626444904316/work
```
I just ignored the `source build_env_setup.sh` step
