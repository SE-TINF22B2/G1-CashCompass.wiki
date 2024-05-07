# Code-structure
One of our goals is working in parallel. For achieving this, we want to separate most of the data structure from the UI.
This is done by creating a plugin which handles following points:
- Call the api endpoints
- Catch API errors
- authenticate a user
- fetch data for all endpoints
- implement data model and it's functional abilities
- create state of a users account from all data fetched from the api
- write new data to the api
- provide or act as the interface for all data related functions for the frontend.

From the main package, we can include these functions and use them. This approach enables us to prepare mock data in the plugin and start developing both UI and the backend simultaneous. Another advantage is that we can only export interfaces and not directly interact with the backend logic in the UI which makes it easier for changing and extending functionalities inside the logic without caring about effects on the frontend.

# Plugin
The plugin is a second dart package named 'cashcompass_hook'. We orientate the file-structure on dart's expected structure (see [here](https://dart.dev/guides/libraries/create-packages)).
## Connection to the server
We want to split work on the data-model and api connections. So we use the abtract class **Connector** as an interface which can be used as the base for all server interactions. This interface needs to be implemented somewhere if we want to work with it. The first benefit is that we can create all data-driven logic without even having the data available. A second benefit is that we only need to mock this interface for testing purposes.

## Connection
### REST classes
All REST-server calls should use the **rest_client** class. This class wrapps basic REST functions, where for example custom exceptions can be added. The class **secured_rest_client** is supposed to handle authentication and should extend called functions with given tokens etc. 
### HTTP-Errors
We can cover a lot of server-side errors etc. via HTTP-error-codes. For catching these, we wrap all requests in an error-handler (**ErrorHandler** - we should rename this to HTTP-error-handler or sth.). This **Errorhandler** can be extended for specific calls and expects a response-code and every code which is not this code should throw an error. These errors are defined in the class **APIExceptions**. More api-exceptions can be added via factory constructors.
### Connecting classes with DTOs
Our goal is to abstract the data laying on the server from the classes in our application. This can be achieved by using DTOs. A DTO represents  the data laying on the server and is the class for interactions between the record and the database (for example adjusting the amount of a transaction). 
In each DTO must be a function for converting the DTO into a record where everything is parsed and ready for usage. This functions is a **Future** which gives the option for async tasks or methods while creating the record. Perhaps this can help us. Because we want the DTO to be the only Gate for changing data on the server for one record, this is the place where the calls are supposed to happen and the DTO should contain a reference to the **Connector**. 
When a new data-object is created, we want 
### Record
We will use two classes for ever element which can be stored on the server. A 'record' and a DTO. The **record** is used for implementing every kind of logic, while the DTO represents the data laying on the server and handles the server interaction. When we create a new object which should be stored on the server.

#### Class structure
The class structure related to record can be generalised for every record from the database.
A record-type (for example: account or the user) need a record class which has one DTO and a factory. The factory is used for creating the object from a DTO. These factories should use asynchronous functions for covering the case where more information need to be read from the server. A DTO gets a reference to the connector and a connector create the record via the factories.
#### Creating a record locally
![](https://github.com/SE-TINF22B2/G1-CashCompass/blob/a57bd6563ec4ce2d79456b7a22f271b193e09f36/wiki/createRecordLocally.drawio.png)

If a new record gets created on the client, our priority is that a user cannot recognise a delay in the app. So we create a record via a factory, which creates a DTO (has no id at this point) and triggers a createOnServer function. This functions is async and updated the id attribute in the DTO. The id is the indicator, whether a DTO exists on the server.
#### Modifying record
![](https://github.com/SE-TINF22B2/G1-CashCompass/blob/3bb619c86f74d388777ca9a87df827704fa5ec74/wiki/changeAttribute.drawio.png)

Manipulations happen primarily locally for the user. The data gets changed in the record and a method must be called for the specific modification through the API/connector. The server should return the modified value for comparisons if everything is right.
#### Reading record from database
![](https://github.com/SE-TINF22B2/G1-CashCompass/blob/d23c5d0370626e7b9c57ecd7f3453755e317d16f/wiki/readRecordFromDb.png)

This diagram displays the procedure where any record is read from the database. At some point, the connector to the server is responsible for initiating the procedure when data is read (any amount). Then factories are called to construct the records. Record receive a reference to the  DTO because every manipulation on the server happens through the DTO (which also has a reference to the connector, e.g. the manipulation).

