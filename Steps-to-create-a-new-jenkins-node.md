1) Create new user (?with sudo) and `~/jenkins` folder
2) Put necessary ssh keys into `~/.ssh/authorized_keys`
3) Install the following system packs:
```
sudo apt install openjdk-11-jdk git xvfb jq
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
sudo apt install python3.8 # and pip for python3.8
sudo apt install python3.8-distutils
```
(!) Don't remove system python e.g. python 3.12 for Ubuntu 24.04

4) Ask admins to allow connection between jenkins master host e.g. 10.10.12.15 (zeus) and your new host if not yet. Ask devops to add your new node to jenkins config with the user and the folder from _(1)_.
5) Check that pip is for python3.8.
Install the following python3 packs:
```
pip config set global.break-system-packages true # for Ubuntu 24.04
pip install wheel setuptools
pip install docker==6.1.3 docker-compose
pip install selenium webtest nose3
```
Create symlink `nosetests3` to the installed `nosetests` binary.

6) Copy actual postgress dbdump into `~/jenkins/static`
7) `git clone https://github.com/ispras/lingvodoc.git`. Try `docker-compose up -d` within lingvodoc/docker folder.