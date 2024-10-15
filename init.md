
# Initiate a Docker Container

## For Linux Only

If server mode 

```bash 
ssh -L 8888:127.0.0.1:8888 <user>@<ip>
```
```bash
docker volume create neurodesk-home
```
```shell
sudo docker run \
  --shm-size=1gb -it --privileged --user=ang --name neurodesktop \
  -v ~/neurodesktop-storage:/s3/neurodesktop \
  --mount source=/s3/docker_storage/neurodesktop/storage,target=/neurodesktop-storage \
  --mount source=/s3/docker_storage/neurodesktop/home,target=/home/jovyan \
  -e NB_UID="$(id -u)" -e NB_GID="$(id -g)" \
  -p 8888:8888 \
  -e NEURODESKTOP_VERSION=2024-05-25 vnmd/neurodesktop:2024-05-25
```
