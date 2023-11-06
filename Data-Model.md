# ***Currently WIP***
This is the description of the data model.
How the Buchungssystem is working. All the soll an haben stuff.
How the things are represented in the ERM.

# Generelles Prinzip
In order to represent the use cases of our application effectively, we have chosen to employ an accounting system akin to double-entry bookkeeping. In this system, we maintain accounts, which serve as repositories for funds held in entities such as banks or for the expenditure of funds. Each account can be categorized as either an asset or a liability account. Asset accounts mirror assets, such as funds held in a bank, while liability accounts reflect obligations and expenses. Notably, categories, which represent expenditures, are categorized solely as liability accounts. The classification of whether an account is an asset or a liability account is stored within the "Account" entity.

## Transaktionen
Transactions are structured according to the classic accounting equation: "Debit (Soll) and Credit (Haben)." Consequently, we only store the sum of the debit and credit sides for a given transaction, along with the timestamp. The overall state of all accounts derives from the aggregate of all transactions. Accounts may take on the attributes of "Friend Accounts" or "Categories," wherein additional information pertinent to these types is stored.

## Wiederkehrende Transactions
ecurring transactions are characterized by a start and end timestamp, a sum, an asset account, and a liability account, in addition to an interval. The interval is stored as a string in the Cron notation. When the status of all accounts is computed, these transactions must be inserted for each calculation until the designated end timestamp is reached. We opt to refrain from inserting these into the database at regular intervals, as this could lead to potential omissions if the server is offline or inactive, assuming a solution involving Cron jobs.

## Friend Accounts
Friend accounts represent either liabilities or claims against a specific friend and are classified as liability accounts. These accounts are associated with the "Friendship" entity, where additional information is stored. If the friend also uses the application, this table can be used to establish a connection between the account and the respective user for potential future activities, such as profile picture exchanges or other interactions.
