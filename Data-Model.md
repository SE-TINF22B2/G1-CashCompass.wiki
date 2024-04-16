# ***Currently WIP***
This is the description of the data model.
How the Buchungssystem is working. All the soll an haben stuff.
How the things are represented in the ERM.
[help](https://www.example.com)
# General principle
In order to represent the use cases of our application effectively, we have chosen to employ an accounting system akin to double-entry bookkeeping. In this system, we maintain accounts, which serve as repositories for funds held in entities such as banks or for the expenditure of funds. Each account can be categorized as either an asset or a liability account (active and passive). Asset accounts mirror assets, such as funds held in a bank, while liability accounts reflect obligations and expenses. Notably, categories, which represent expenditures, are categorized solely as liability accounts. The classification of whether an account is an asset or a liability account is stored within the "Account" entity. [basics of transactions](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Basics-of-Transaction)


## ER-Diagram
![ER-Diagramm created with draw.io](https://github.com/SE-TINF22B2/G1-CashCompass/blob/84ae0465fc0e2fc55d132931d97765e3574e1574/wiki/ER-Diagramm.svg)
### Account
A account represents a active or passive account from one user. Each user has multiple accounts which should model his funds and spendings.
Most of the time spendings are just categories. Categories are accounts with some more attributes.

### Recurring transactions
Recurring transactions are stored with a amount, start- and end-date, an interval and the active and passive account. With these information, it's possible to calculate every transaction which should have took place in the system, without actually need to check daily whether a transaction needs to be inserter.
The interval is stored in the [cron-notation](https://de.wikipedia.org/wiki/Cron).
When the state of all transactions is calculated, all timestamps, where these transactions should have took place need to be calculated and inserted to the state.


### Bookings
Bookings represent [transactions](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Basics-of-Transaction#transactions).

### Friend Accounts
Friend accounts represent either liabilities or claims against a specific friend and are classified as liability accounts. These accounts are associated with the "Friendship" entity, where additional information is stored. If the friend also uses the application, this table can be used to establish a connection between the account and the respective user for potential future activities, such as profile picture exchanges or other interactions.

## State of a Users accounts
The overall state of all accounts derives from the aggregate of all transactions. Accounts may take on the attributes of "Friend Accounts" or "Categories," wherein additional information pertinent to these types is stored.
The amount of money contained in a account is calculated from all transaction on the debit and credit side up to the current (or choosen) timestamp. The calculation is based on the closure of accounts in accounting.

## Restrictions to overcome
[] The is no way for storing sum up multiple accounts
