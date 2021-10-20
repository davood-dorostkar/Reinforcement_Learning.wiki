## Important!
before start, check `pytorch` & `cuda` & `nvidia driver` version compatibility (explained below)

## Install Nvidia driver
> only on your system, not in docker

check which drivers can be installed on your system. use this [Link](https://www.nvidia.com/Download/index.aspx?lang=en-us) to find your latest driver.
```
sudo apt install nvidia-diver- [double tab]
```
## Install CUDA:
> if using Nvidia/Cuda docker, you do not need this inside docker, but you have to install cuda in the host computer

you should select a compatible driver-cuda pair version (cuda version that is used in docker image or will be installed manually)

[Link](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html#cuda-major-component-versions__table-cuda-toolkit-driver-versions)

[Link](https://docs.nvidia.com/deploy/cuda-compatibility/)

![](https://github.com/davood-dorostkar/Reinforcement_Learning/blob/main/cuda-compatibility-table.png)
![](https://github.com/davood-dorostkar/Reinforcement_Learning/blob/main/cuda-compatiblity-architecture.png)

For CUDA 11.0
```
wget http://developer.download.nvidia.com/compute/cuda/11.0.2/local_installers/cuda_11.0.2_450.51.05_linux.run
sudo sh cuda_11.0.2_450.51.05_linux.run
```
## Install Cuda-Container-Toolkit
this is required for container-gpu communication
```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
   && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
   && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
```
```
sudo apt-get update
```
```
sudo apt-get install -y nvidia-docker2
```
restart docker:
```
sudo systemctl restart docker
```


## Use pytorch docker:
Install which version you need in [Link](https://hub.docker.com/r/pytorch/pytorch/tags). recommended: `1.7.1-cuda11.0-cudnn8-devel` <br>
`python`, `cuda`, `cudnn`, `pytorch`, `numpy`, `conda` are pre-installed

## Install Python:
> not needed if using above docker

[Link](https://github.com/davood-dorostkar/Docker/wiki/02_pytorch_docker)

## install PyTorch:
> not needed if using above docker

[Link](https://github.com/davood-dorostkar/Docker/wiki/02_pytorch_docker)