<b>Docker Commands:</b><br />
<b>Installation:-</b><br />
-------------

sudo apt-cache search docker.io
sudo apt install docker.io<br />
For dabian if package is not aviliable then download a deb package from the net<br />
------------------------------------------------------------------------------/<br />
<b>After Installation:-</b>
------------------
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
-------------------------------------------------------------------------------/<br />
To download the required operating system we can use this procedure
<br />
docker search ubuntu:latest
<br />
<h4>.Here we use latest for the latest version</h4>
<br />
docker pull ubuntu:latest
<br />
<h4>.Here we use above command to Download the required image from the docker hub</h4>
<br />
<h4>.TO upload your own image you required an account in docker hub</h4>
<br /><h4>first you have to login to your account from the docker</h4>
<br />
docker login<br />
it will ask to enter username and password<br />
docker commit containername 
docker push containername your repo<br />
 