1) Create new user (?with sudo) and 'jenkins' folder in its home 
2) Put necessary ssh keys into .ssh/authorized_keys
3) Install the following system packs:
```
sudo apt install openjdk-11-jdk git xvfb jq
sudo apt install python3.8 # and pip for python3.8
sudo apt install python3.8_distutils
```
4) Ask admins to allow connection between jenkins master host e.g. 10.10.12.15 (zeus) and your new host. Ask devops to add your new node to jenkins config with your user and with root folder 'jenkins' in its home.
5) Check that 'python3' link points to python3.8 binary. Check that pip is for python3.8.
Install the following python3 packs:
```
pip config set global.break-system-packages true # for 24.04
pip install docker==6.1.3 docker-compose
pip install -r server_requirements_1.txt
pip install -r server_requirements_final.txt
```
6) Clone `https://github.com/ispras/lingvodoc.git`. Copy actual postgress dbdump into lingvodoc/docker/dbdump
7) Try 'docker-compose up -d' within lingvodoc/docker folder