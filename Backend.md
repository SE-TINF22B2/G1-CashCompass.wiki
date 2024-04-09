# Technical Docs

## CAP
The [SAP Cloud Application Programming Model (CAP)](https://cap.cloud.sap/docs/) is a framework of languages, libraries, and tools for building enterprise-grade services and applications. It guides developers along a 'golden path' of proven best practices and a great wealth of out-of-the-box solutions to recurring tasks.

CAP provides a unified development approach, enabling developers to design, build, deploy, and manage applications using a single, cohesive framework. This simplifies the development lifecycle and promotes consistency and standardization across projects, regardless of the underlying technologies or databases.

At the center of CAP lies a model-driven development approach, allowing developers to define data models, business logic, and service definitions using a declarative syntax. This abstraction layer enables rapid prototyping, simplifies complex data structures, and fosters collaboration between developers and domain experts.

CAP accelerates developer productivity through features such as auto-generated APIs, data validation, error handling, and support for asynchronous programming. It also has built-in support for versioning, testing, and continuous integration/continuous deployment (CI/CD).

For more information on the architecture of our server, have a look in the [wiki](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Architecture#server).

# Local development
Currently, we only use an in-memory SQLite database for local development.
The server can be started locally with `npm run start`, which starts the server in watch mode, this means on every file change the server gets restarted.

Make sure you have installed typescript and ts-node locally: `npm i -g typescript ts-node`