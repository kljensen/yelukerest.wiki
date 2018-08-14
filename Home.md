Welcome to the yelukerest wiki!

## Migrations

As of 13 Aug 2018, the [apgdiff tool does not support pg10 sequences](https://github.com/fordfrog/apgdiff/pull/228). I have a [pg10 branch](https://github.com/kljensen/apgdiff/tree/pg10) in a fork that incorporates the patch for pg10 and also the latest [subzero branch](https://github.com/kljensen/apgdiff/tree/pg10). When running `subzero migrate`, I had to noodle with their code in order to override `USE_DOCKER_IMAGE` in [env.js](https://github.com/subzerocloud/subzero-cli/blob/master/src/env.js).

## Up and running on a new system

There are a number of manual steps to get up-and-running with a new instance for a new class.

1. Clone repo; cd to the repo directory.
2. `npm install`
3. Create the `.env` file. This should be like the following
    ```
    # Docker specific configs
    # use only letters and numbers for the project name
    COMPOSE_PROJECT_NAME=yelukerest

    # Development/production config. REMOVE THIS COMPLETELY
    # TO SET TO FALSE. TODO: make it harder to accidentally turn
    # on this flag. Currently, setting DEVELOPMENT=false turns
    # on development! This is a security risk.
    DEVELOPMENT=1

    # Global configs
    JWT_SECRET=REPLACE-ME

    # DB connection details (used by all containers)
    DB_HOST=db
    DB_DEV_HOST=localhost
    DB_PORT=5432
    DB_NAME=app
    DB_SCHEMA=api
    DB_USER=authenticator
    DB_PASS=REPLACE-ME


    # OpenResty
    POSTGREST_HOST=postgrest
    POSTGREST_PORT=3000
    SWAGGER_JWT=REPLACE-ME
    SWAGGER_INFO_TITLE='API (using PostgREST)'
    SWAGGER_INFO_DESCRIPTION='This API is dynamically generated from the Database by PostgREST. Most API endpoints require a valid Bearer authentication using JWT.'

    # Authapp
    AUTHAPP_HOST=authapp
    AUTHAPP_PORT=4000
    AUTHAPP_SESSION_SECRET=REPLACE-ME
    AUTHAPP_DB_USER=authapp
    AUTHAPP_DB_PASS=REPLACE-ME

    # For production, use Yale
    #AUTHAPP_CAS_HOST=secure.its.yale.edu
    # For testing, use the three lines below.
    # This should match the MOCKCAS_HOST_PORT, below.
    AUTHAPP_CAS_HOST=localhost:8083
    AUTHAPP_CAS_SERVICE_VALIDATE_HOST=mockcas:5432
    AUTHAPP_CAS_PROTOCOL=http

    # MockCas app
    MOCKCAS_PORT=5432
    MOCKCAS_HOST_PORT=8083

    # ElmClient
    ELMCLIENT_HOST=elmclient
    # That port number is hard-coded in a few places---beware.
    ELMCLIENT_PORT=4321
    ELMCLIENT_COURSE_TITLE=MGT5455
    ELMCLIENT_PIAZZA_URL=REPLACE-ME

    # Redis
    REDIS_HOST=redis
    REDIS_PORT=6379


    # PostgREST
    DB_ANON_ROLE=anonymous
    DB_POOL=10
    #MAX_ROWS=1000
    #PRE_REQUEST=
    SERVER_PROXY_URI=http://localhost:8080/rest/

    # PostgreSQL container config
    # Use this to connect directly to the db running in the container
    PG_DOCKER_IMAGE=postgres:10.4
    SUPER_USER=superuser
    SUPER_USER_PASSWORD=REPLACE-ME

    # RabbitMQ
    RABBITMQ_DEFAULT_USER=admin
    RABBITMQ_DEFAULT_PASS=REPLACE-ME

    # Backup credentials
    BACKUP_S3_SECRET_ACCESS_KEY=REPLACE-ME
    BACKUP_S3_ACCESS_KEY_ID=REPLACE-ME
    BACKUP_S3_REGION=us-east-1
    BACKUP_S3_BUCKET=REPLACE-ME
    BACKUP_S3_PREFIX=cpsc-213-spring-2018
    BACKUP_S3_OBJECT_NAME=dev-backup
    BACKUP_SCHEDULE=@hourly

    # Shared terminal
    SHAREDTERMINAL_HOST=sharedterminal
    SHAREDTERMINAL_PORT=8080
    ```
2. `docker volume create --name=yelukerest-pg-data`, or whatever volume you specified in the .env
3. Start the db image `docker-compose -f ./docker-compose.base.yaml -f ./docker-compose.prod.yaml up db`
3. Run migrations `./bin/migratedb.sh .env`
4. Set the passwords for 'authenticator' and 'authapp' in the database. Run `./bin/db_connect.sh`
   ```
   ALTER USER authenticator WITH PASSWORD 'wooley-woot-woot'
   ALTER USER authapp WITH PASSWORD 'wooley-woot-woot'
   ```
5. Stop the db image
6. Start all the images `docker-compose -f ./docker-compose.base.yaml -f ./docker-compose.up.yaml up`
