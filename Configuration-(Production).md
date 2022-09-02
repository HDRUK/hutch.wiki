# Manager
Set the environment to `Production`:
- `ASPNETCORE_ENVIRONMENT=Production`

Set the SSL certificates:
- `ASPNETCORE_Kestrel__Certificates__Default__Path=<path>`
  - **path**: the path to the `.pem` file
- `ASPNETCORE_Kestrel__Certificates__Default__KeyPath=<path>`
  - **path**: the path to the `.key` file
- If you are using Docker, these paths must be the paths to the certs **inside the container**. You will also need to mount the location of the certificate to the container. e.g. the directory for the certificate could be `/certs` inside the container.

Set the database connection string as an environment variable:
- `ASPNETCORE_ConnectionStrings__Default=Host=<host>;Username=<username>;Port=<port>;Password=<password>;Database=<db>`
  - **Host**: the URL to your database server. If running in docker-compose, use the DB service name.
  - **Username**: the username for the DB
  - **Password**: the password for the DB
  - **Port**: the port number for the DB, e.g. 5432 for postgres
  - **Database**: the name of the DB on the server

Set the message queue credentials:
- `ASPNETCORE_JobQueue__HostName=<host name>`
  - the host of the rabbitmq server. If using docker-compose, use the queue service name.
- `ASPNETCORE_JobQueue__UserName=<username>`
  - the username of the message queue. NB: use the same one from [Message Queue](#message-queue)
- `ASPNETCORE_JobQueue__Password=<password>`
  - the password of the message queue. NB: use the same one from [Message Queue](#message-queue)

# Agent
Set up the logging DB:
- `LOG_DB_HOST=<host>`
- `LOG_DB_DATABASE=<db name>`
- `LOG_DB_USERNAME=<username>`
- `LOG_DB_PASSWORD=<password>`
  - **Generate a good random one!**
- These settings may be different to the ones in [Database](#database)

Set up the data source configuration:
- `DATASOURCE_NAME=<name>`
  - this will also be the name of the queue on the message queue server for the data source
- `DATASOURCE_DB_HOST=<host>`
- `DATASOURCE_DB_DATABASE=<db>`
- `DATASOURCE_DB_USERNAME=<username>`
- `DATASOURCE_DB_PASSWORD=<password>`
- The `DATASOURCE_DB_` settings may be different to the ones in [Database](#database)

Set up with manager connection:
- `MANAGER_URL=<url to manager>`
  - `https://<host>[:port]` NB: if using docker-compose, `host` is the service name

Set up the message queue connection:
- `MSG_QUEUE_HOST=<host>`
  - the host of the rabbitmq server. If using docker-compose, use the queue service name. Needs to match `ASPNETCORE_JobQueue__HostName` above.

# Database
- `POSTGRES_USER=<username>`
- `POSTGRES_PASSWORD=<password>`
  - **Generate a good random one!**
- `POSTGRES_DB=<db name>`

# Message Queue
Change the default user / password for queue and manager.
- `RABBITMQ_DEFAULT_USER=<username>`
- `RABBITMQ_DEFAULT_PASS=<password>`
  - **Generate a good random one!**