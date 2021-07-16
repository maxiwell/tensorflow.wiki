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

Open-CE always builds the project and removes all source code and repositories. 