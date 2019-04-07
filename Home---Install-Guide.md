#### Component installation
Reternal components are primarily aimed to be run as docker containers since the component configuration depends on environment variables set by docker-compose or the dockerfile. A docker-compose with all the default options can be found in this repository.

#### Pre-Requirements
  - docker
  - docker-compose
  - python 3.6
  - pip (3)


There are three major configuration files that need to be adjusted during/after the installation process:
  - Adjusting the **docker-compose.yml** file
  - Adjusting the **navigator-reternal.json** file



#### Getting started
- **Clone the quickstart repo to your system:** `git clone https://github.com/d3vzer0/reternal-quickstart --recurse`
- **Navigate to the reternal-quickstart directory:** `cd reternal-quickstart`
- **Install pip dependencies:** `pip3 install -r requirements.txt`
- **Create unique keys for JWT and Session tokens:** `python3 manage.py -a update -t compose`



When done, execute '`docker-compose up -d --build`' inside the root reternal-quickstart directory to run all the services. The latest version from the Development branch will be pulled and build.

#### Post-setup
The quickstart repo contains a management script called 'manage.py'. You can use this script to create your first user and import already existing techniques. 

- **Configure all variables and create first user:** `python3 manage.py -a install -t all`

You can now open a browser of choice and navigate to http://localhost. Use the credentials you just created via the manage.py script.

##### Individual options
- **Create user:** `python3 manage.py -a create -t user`
- **Import Mitre DB:** `python3 manage.py -a import -t mitre`
- **Import Techniques:** `python3 manage.py -a import -t mapping`
- **Create Default commands:** `python3 manage.py -a create -t command`
