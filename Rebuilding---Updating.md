In the case something breaks and/or an update is released with new features (from Dev) you'll have to rebuild the containers. You can rebuild the containers in the following order inside the quickstart directory:

`docker-composos stop`
`docker-compose build`
`docker-compose up -d --force-recreate`
