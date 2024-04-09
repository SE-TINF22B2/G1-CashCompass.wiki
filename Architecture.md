# Architecture
On this page, all of our architecture designs can be found. This is done by starting with a broad overview of the application and then zooming into different components.

## Top Level
Starting with a top level view of the application, the different bigger parts can be seen. This includes a server, that accesses our SIP (Stock Information Provider) and the database. The server offers an API of some kind that is consumed by the Client. The client is split up into two parts. The FAIL (Finance Accounting Information Logic) handles all of the logic on client side. It does so by accessing a local storage, so data can be offererd even when no connection to the server is available. The GUI component consumes the FAIL and takes care of displaying the data.

![0_Top_Level](https://github.com/SE-TINF22B2/G1-CashCompass/assets/74311832/608d31fe-dfb3-4150-8e1a-4b57cb972858)

## Detailed top level
In this diagram, a more detailed description of the big three components can be found.

The server handles the request with a dedicated component. Authentication and authorization is done in a component, so for each request the request handler can check whether the request is allowed. After that check, the request handler can get all data from the logic component, that consumes the database and the SIP.

The FAIL contains the logic for our application. The logic describes everything that needs to be done with the user-data except storing and displaying the data. It's main responsibilities are storing data locally and keeping the data consistent between the server and the locale storage, creating a chart of accounts out of the stored data, offering the data for the UI, and handling authentication agains the server.

The UI component is the smallest one in relation to components as all the logic of the client can be found in the FAIL. The controller gets all data from the FAIL and handles asynchronous events. The GUI gets its data from the controller and takes care of showing it. 

![1_Top_Level](https://github.com/SE-TINF22B2/G1-CashCompass/assets/74311832/506d66d4-323e-435a-980e-69f865eb32c8)

## Server 
The main tasks of our Server are storing the data that comes from the FAIL and serving data to the FAIL. As most of our application logic can be found in the FAIL, the server is structured rather simple as it does not need loads of application logic. The small amount of existing logic is structured in two components, one for the application logic and one for auth related things. The logic is consumed by the request handler, that takes and serves data to the logic component.
![2_Server](https://github.com/SE-TINF22B2/G1-CashCompass/assets/74311832/51f7c8e8-5903-48c8-a6f8-5e57e7f44aab)

## FAIL (Finance Accounting Information Logic)
The fail has can be split into two parts: First, a mechanism for managing and storing the data and second, the logic for creating a chart of accounts.
### Managing Data
The part which manages data can be seen in the component Data Processing and its capabilities are split up into components.
The actual data is stored in Data Storage as a collection of objects where each object represents an entry in the database. This data is consumed through the component Data Processing. This component is the main interface for interacting with data like retrieving, creating, and deleting data. Each of this actions is supposed to be first applied to the Data Storage and after that in an async mechanism this changes will be propagated to the server and locale storage via the serialiser. The serialiser handles whether the data from the locale or remote storage should be used for a reading procedure and distributes the data to both the server and locale storage in a storing procedure.
The communication if handled by a HTTP wrapper which also provides an interface for managing the authentication.

![2_FAiL](https://github.com/SE-TINF22B2/G1-CashCompass/assets/74311832/8a7f7902-67a6-4cb0-b9b8-c9969508701e)


### Chart of Accounts
The chart of accounts is mainly created and manipulated via the component "Kontenrahmen". This component will be used as a collection for manipulation methods for manipulating the data stored in the "Datenspeicher". Additionally, this component can also provide methods for retrieving a collection of information which will be requested by the UI.

The Stocks component split up from the rest because we want to separate this logic of managing the stock data from the actual accounts, because the stock component needs to provide the price data for the according stock.

## UI
The UI itself also has a controller, even though all data management is done in the FAIL. The controller consists of two components: The data accesses the fail and is started by the startup component, that initiates everything when the app is opened. The router components takes the data from the controller and corresponding page. Each page is also an own component, the are build with existing UI components from some form of library.

![2_GUI](https://github.com/SE-TINF22B2/G1-CashCompass/assets/74311832/00e0aef3-d7da-4439-8ad5-6ae49f77a384)
