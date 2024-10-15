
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
  -v ~/neurodesktop-storage:/neurodesktop-storage \
  --mount source=neurodesk-home,target=/s3/docker_storage \
  -e NB_UID="$(id -u)" -e NB_GID="$(id -g)" \
  -p 8888:8888 \
  -e NEURODESKTOP_VERSION=2024-05-25 vnmd/neurodesktop:2024-05-25
```
