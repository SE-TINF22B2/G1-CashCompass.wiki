# Usage of technologies
In this document, we will list how we implement the principles and "normal" ways given by the the technologies and frameworks in our project

*Table of contents*
- [CAP](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Usage-of-technologies#cap)
- [Flutter](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Usage-of-technologies#flutter)

## CAP
The CAP framework features a mix of proven and broadly adopted open-source and SAP technologies, some of which we use in our project. On top of these open source projects, CAP adds mainly two big things:
- Core data services (CDS), that we use to model our domain and services
- Service SDKs, from which we use the JavaScript/TypeScript SDK, to implement and consume external and internal services.

CAP mainly focuses on the Domain of the application. This fact influences the whole application. Our Domain model is at the center of the server and directly influences the other parts, in example the services, that directly adopts it and serves and receives the data as given in the model. More on CDS can be found [here](https://cap.cloud.sap/docs/cds/).

In the following list, more things we directly adapt from CAP can be found. In general, it can be said, that we adhere to the principles and design of CAP for almost everything basic. 
- [Querying & Views](https://cap.cloud.sap/docs/about/#querying)
- [Services & Events](https://cap.cloud.sap/docs/about/#services)
- [Grow as you go principle](https://cap.cloud.sap/docs/about/#grow-as-you-go)
- A lot more granular things that would push the limits of this list :)

Although we develop near to the intended way of CAP, there are some differences.
- CAP offers easy support to serve Fiori UIs, but as we develop our own mobile app, we do not use that
- The specified database to use is the SAP HANA, but as this costs money, we will use a free PostgreSQL

So to get started, it can be useful to go through [this](https://cap.cloud.sap/docs/get-started/in-a-nutshell) excellent tutorial part of the doc, except the part on how to serve UIs, as we do not use the easy provided Fiori UIs.

## Flutter
This project follows the rules recommended by Flutter for designing apps. These rules, or guidelines, make the app look good, easy to use, and work smoothly. You can learn more about these guidelines by checking out the Flutter documentation at this link:
[Flutter Documentation](https://flutter.dev/docs)
These rules have played a key role in shaping and building the project to provide a great user experience, but they can be quiet flexible due to the many packages we could use from the flutter community.

The FAIL does not follog any Flutter design guidelines because we only rely on the structure of a flutter package but we simply just use the language dart.