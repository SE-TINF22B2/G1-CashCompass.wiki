# Api documentation
For documenting the provided REST api, we use [Swagger](https://docs.nestjs.com/openapi/introduction), which is supported by NestJS. The CLI Plugin is enabled, which covers most of the needed things to document. It doesn't cover in which format the data is returned from the endpoints. For that, the [Prisma Class Generator](https://github.com/kimjbstar/prisma-class-generator) is used, which only purpose is to generate classes that document how the returned data will look. 

To access the api docs, either start the project locally and go to [this](http://localhost:3000/api/) page or access the [deployed version](https://cashcompass-backend.onrender.com/api). It can be used to identify which endpoints are available, in which format data will be send and received and even to send the requests to create data or test the behaviour manually.

# Code Documentation
For documenting all the code of the backend, we use [compodoc](https://compodoc.app/), which is a documentation tool for NestJS and Angular. It's written by documenting directly in the code in the format defined by [JSDoc](https://jsdoc.app/).

To access the code docs, either start the project locally and go to [this](http://localhost:3000/doc/) page or access the [deployed version](https://cashcompass-backend.onrender.com/doc).
