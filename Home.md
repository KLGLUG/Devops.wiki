Docker Commands:
Installation:-
-------------

sudo apt-cache search docker.io
sudo apt install docker.io<br />
------------------------------------------------------------------------------/<br />
service docker start<br />
docker<br />
------------------------------------------------------------------------------/<br />
then download busybox-image.tar<br />
sudo docker load -i busybox-image.tar<br />
sudo docker run -it busybox:latest<br />
sudo docker pull busybox:latest<br />
docker ps<br />
docker start high_bartik<br />
docker attach high_bartik<br />
docker stop high_bartik<br />
-------------------------------------------------------------------------------/<br />
docker ps -a<br />
docker run -dti --name=test busybox:latest<br />
docker top test<br />