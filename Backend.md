# Technical Docs

The backend in the deployed version can be found [here](https://cashcompass-backend.onrender.com/api).

For our backend, we use [NestJS](https://docs.nestjs.com/). For our database, we decided for a PostgreSQL. To access the database from the NestJS code, we want to use an ORM: The one recommended from Nest is [Prisma](https://www.prisma.io/).

The latest deployed version can be found [here](https://cashcompass-backend.onrender.com/api).

### NestJS
Add more here...
##### Exception handling
For most of the exception handling, the [exception filters of nestjs/prisma](https://nestjs-prisma.dev/docs/exception-filter/) will be used. It catches all exceptions from prisma and maps it to the correct http status code. This helps to keep the business logic code cleaner and helps not to write duplicate code. If there are exceptions that get thrown manually, the correct message and status code get send to the client.


### Prisma
Prisma uses a schema to define the structure of the database. From this schema, the database tables can be created. Moreover, it offers the opportunity to use the [Prisma Client](https://nestjs-prisma.dev/) to access and query the database in a typesafe way.

### PostgreSQL
For local development, we use a postgres instance in a docker container. For that, Docker and docker-compose is used to manage multiple containers, one for the database and one for the NestJS server itself.

# Local development
To start the server locally, there are two options. Make sure you have [Node.js](https://nodejs.org/en), [Docker](https://www.docker.com/) and [docker-compose](https://docs.docker.com/compose/) installed.

### Production mode
If you only want to consume the NestJS api and dont want to make changes to it, you can just spin up the two containers (NestJS api and postgresSQL instance) via `npm run start:docker` to view the logs or via `npm run start:docker:bg` to run it in the background.

### Development mode
If you want to develop and make changes to the api, its enough to only run the database container via `npm run start:db`. The NestJS application can be started with `npm run start:dev` to start it in watch mode, so every time nest notices a change, it restarts.

#### Database changes
In case the database schema has changed since your last start, its necessary to update your postgreSQL instance via `npx prisma db push`. This applies all migrations and makes sure your database is in sync with the schema. Every time you make a change to the schema while developing, a migration must be made. This can be done via `prisma migrate dev --name "moin meister"`.

# Api documentation
For documenting the backend, we use [Swagger](https://docs.nestjs.com/openapi/introduction), which is supported by NestJS. The CLI Plugin is enabled, which covers most of the needed things to document. It doesn't cover in which format the data is returned from the endpoints. For that, the [Prisma Class Generator](https://github.com/kimjbstar/prisma-class-generator) is used, which only purpose is to generate classes that document how the returned data will look. 

To access the docs, start the project locally and go to [this](http://localhost:3000/api/) page. It can be used to identify which endpoints are available, in which format data will be send and received and even to send the requests to create data or test the behaviour manually.