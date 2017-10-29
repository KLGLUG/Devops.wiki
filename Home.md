Docker Commands:
Installation:-
-------------

sudo apt-cache search docker.io
sudo apt install docker.io
------------------------------------------------------------------------------/
service docker start
docker
------------------------------------------------------------------------------/
then download busybox-image.tar
sudo docker load -i busybox-image.tar
sudo docker run -it busybox:latest
sudo docker pull busybox:latest
docker ps
docker start high_bartik
docker attach high_bartik
docker stop high_bartik
-------------------------------------------------------------------------------/
docker ps -a
docker run -dti --name=test busybox:latest
docker top test