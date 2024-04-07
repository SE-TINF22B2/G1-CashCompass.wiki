# Architecture
On this page, all of our architecture designs can be found. This is done by starting with a broad overview of the application and then zooming into different components.

## Top Level
Starting with a top level view of the application, the different bigger parts can be seen. This includes a server, that accesses our SIP (Stock Information Provider) and the database. The server offers an API of some kind that is consumed by the Client. The client is split up into two parts. The FAIL (Finance Accounting Information Logic) handles all of the logic on client side. It does so by accessing a local storage, so data can be offererd even when no connection to the server is available. The GUI component consumes the FAIL and takes care of displaying the data.

![0_Top_Level](https://github.com/SE-TINF22B2/G1-CashCompass/assets/74311832/70b71dfc-dbfb-4483-a797-93a5949e9a8f)

## Detailed top level
In this diagram, a more detailed description of the big three components can be found.

The server handles the request with a dedicated component. Authentication and authorization is done in a component, so for each request the request handler can check whether the request is allowed. After that check, the request handler can get all data from the logic component, that consumes the database and the SIP

![1_Top_Level](https://github.com/SE-TINF22B2/G1-CashCompass/assets/74311832/3077340c-c929-4cde-bd5e-986c608ab025)


## Server 
WIP

## FAIL (Finance Accounting Logic)
![2_FAiL](https://github.com/SE-TINF22B2/G1-CashCompass/assets/74311832/2595f84a-23d1-42ca-9017-ead513c57d99)

## UI
![2_GUI](https://github.com/SE-TINF22B2/G1-CashCompass/assets/74311832/452b5f69-7233-4576-98d7-8fd687b201b7)
