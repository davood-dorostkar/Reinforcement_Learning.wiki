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
run a sample train:
```
python train.py task=Cartpole
```