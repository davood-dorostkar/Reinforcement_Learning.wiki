## Installation
Using ubuntu bare docker file:

_Inside docker_
```
apt update &&\
apt -y upgrade &&\
apt install -y python3-pip &&\
apt install wget &&\
wget https://mujoco.org/download/mujoco210-linux-x86_64.tar.gz &&\
tar -xzf mujoco210-linux-x86_64.tar.gz &&\
mkdir .mujoco &&\
mv mujoco210 .mujoco/mujoco210 &&\
rm mujoco210-linux-x86_64.tar.gz &&\
pip install dm_control &&\
export MJLIB_PATH=~/.mujoco/mujoco210/bin/libmujoco210.so &&\
apt -y install libglfw3 libglew2.1 libxrandr2 libxinerama1 libexpat1 libxcursor1 &&\

```
allow access to display:

_Inside host pc_
```
xhost +
```
run docker file:
```
docker run -it --name mujoco -e DISPLAY=$DISPLAY \
--gpus all --rm -v /tmp/.X11-unix:/tmp/.X11-unix:rw [Image ID]
```