Docker Commands:<br />
Installation:-<br />
For **Ubuntu**

sudo apt-cache search docker.io 
sudo apt install docker.io

For **Debian** if package is not available then 
  * download a deb file from net 
  * install it by typing dpkg -i file.deb<br />
                   OR
  * follow this process[this process](https://docs.docker.com/install/linux/docker-ce/debian/) <br />

**Getting started with Docker**<br />

  * service docker start<br />

To see the version of the Docker
  * docker --version<br />

To see what are the images you have(image means the OS/application)
  * docker images<br /> 

To use an image you can use:
  * docker pull image_name:latest (it will get the image from docker repository)<br />
  * sudo docker pull busybox:latest<br />
                     
                         OR

  * first download the required image to load assume busy-box like download busybox-image.tar<br />
  * sudo docker load -i busybox-image.tar<br />
  * sudo docker run -it busybox:latest<br />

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
 