## Install 
login to [NVIDIA](https://developer.nvidia.com/isaac-gym).

Download the file and extract it. [link](https://developer.nvidia.com/isaac-gym-preview)

read installation method in `doc/index.html` to instal in `docker`|`conda`|`system`.

## Install environments
[link](https://github.com/NVIDIA-Omniverse/IsaacGymEnvs)
```
git clone https://github.com/NVIDIA-Omniverse/IsaacGymEnvs.git
cd IsaacGymEnvs
pip install -e .
```
## Run docker
```
docker run --gpus all -it --rm --ipc=host -w="/" -e DISPLAY=$DISPLAY  -v /tmp/.X11-unix:/tmp/.X11-unix:rw --mount type=bind,source=$HOME,target=$HOME IMAGE_ID
```
run a sample train:
```
python train.py task=Cartpole
```