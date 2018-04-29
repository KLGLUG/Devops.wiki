FROM ubuntu</br>
MAINTAINER nveerraghavareddy version: 0.1</br>
RUN apt-get update && apt-get install -y git</br>
RUN git clone https://github.com/KLGLUG/gitlab-installation.git</br>
RUN cd gitlab-installation && sh gitlab.sh</br>

