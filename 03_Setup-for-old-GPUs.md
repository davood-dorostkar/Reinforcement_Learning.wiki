## Compatible versions with Nvidia GT540M:
`Nvidia driver 390`

`cuda 9.1`

`pytorch 0.4.1`
## GPU installations
cuda 9.1 requires Ubuntu <= 17.

To install on newer Ubuntu:

download this [File](https://github.com/davood-dorostkar/Reinforcement_Learning/blob/main/cuda9.1/cuda9-part1.sh). then run (it will restart PC):
```
sudo sh cuda9-part1.sh
```
download this [File](https://github.com/davood-dorostkar/Reinforcement_Learning/blob/main/cuda9.1/cuda9-part2.sh). then run:
```
sudo sh cuda9-part2.sh
```
## Download PyTorch docker:
```
sudo docker pull pytorch/pytorch:0.4.1-cuda9-cudnn7-runtime
```