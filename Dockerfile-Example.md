<br>FROM ubuntu</br>
<br>MAINTAINER nveerraghavareddy version: 0.1</br>
<br>RUN apt-get update && apt-get install -y git</br>
<br>RUN git clone https://github.com/KLGLUG/gitlab-installation.git</br>
<br>RUN cd gitlab-installation && sh gitlab.sh</br>

