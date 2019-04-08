In the case something breaks and/or an update is released with new features (from Dev) you'll have to rebuild the containers. You can rebuild the containers in the following order inside the quickstart directory:

1. `docker-compose stop`
2. `docker-compose build`
3. `docker-compose up -d --force-recreate`

Don't worry, your database is persistent and no data will be lost in the process.
