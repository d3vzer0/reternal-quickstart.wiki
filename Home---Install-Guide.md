# Component installation
Reternal components are primarily aimed to be run as docker containers since the component configuration depends on environment variables set by docker-compose or the dockerfile. A docker-compose with all the default options can be found in this repository.

## Pre-Requirements
  - docker
  - docker-compose
  - python 3.6
  - pip (3)

## Configuration files

There are two major configuration files that need to be adjusted during the installation process:
  - The **docker-compose.yml** file: This file contains the basic networking configuration, such as interfaces to expose, environment variables, config parameters etc.
  - The **navigator-reternal.json** file: This file contains the Reternal mapping for the MITRE ATTCK navigator.

## Getting started
- **Clone the quickstart repo to your system:** `git clone https://github.com/d3vzer0/reternal-quickstart --recurse`
- **Navigate to the reternal-quickstart directory:** `cd reternal-quickstart`
- **Install pip dependencies:** `pip3 install -r requirements.txt`
- **Create unique keys for JWT and Session tokens:** `python3 manage.py -a update -t compose`

## Adjusting docker-compose.yml
### Network interfaces
The docker-compose file consists out of different services that are required for reternal. By default, all services will listen on '127.0.0.1'. To expose interfaces you can adjust the following **ports** option for each of the services, in this case using mongo as example:

    mongodb:
      image: mongo
      restart: unless-stopped
      networks:
        - rtn-backend
      ports:
        - "<your_ip_here>:27017:27017"

If you know what you're doing you can also modify the default port that the service is listening on.

### Environment variables
The docker-compose file contains several environment variables that will have to change depending on your own environment. The JWT_TOKEN and SECRETS were randomly generated during when the management (-a update -t compose) script was executed, so no need to worry about those. The following options are available per service:

* api:
      CORS_DOMAIN: "http://localhost"
      C2_DEST: "http://localhost:9000/api/v1/ping"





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