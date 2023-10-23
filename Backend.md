# Backend - NestJS
For our backend, we use [NestJS](https://docs.nestjs.com/). For our database, we decided for a PostgreSQL. To access the database from the NestJS code, we want to use an ORM: The one recommended from Nest is [Prisma](https://www.prisma.io/).

### Prisma
Prisma uses a schema to define the structure of the database. From this schema, the database tables can be created. Moreover, it offers the opportunity to use the [Prisma Client] to access and query the database in a typesafe way.

### PostgreSQL
For local development, we use a postgres instance in a docker container. For that, Docker and docker-compose is used to manage multiple containers, one for the database and one for the NestJS server itself.