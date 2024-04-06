This page will provide an overview of actions the user can do when using the CashCompass. 

***The approach on this site follows the outline from our general [Project Overview](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Overview).***

### Table of contents
0. [User management](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/User-interface-by-function#0-user-management)
1. [Wallet managemet](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/User-interface-by-function#1-wallet-management)
2. [Transaction tracking](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/User-interface-by-function#2-transaction-tracking)
3. [Expense Analysis](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/User-interface-by-function#3-expense-analysis)
4. [Investment Integration](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/User-interface-by-function#3-expense-analysis)
##### User management
[User management](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Use-cases#1-user-management)
* [Register](https://github.com/SE-TINF22B2/G1-CashCompass/wiki/Use-cases#1.1-register)
* [Login](#login)
* [Logout](#logout)
##### Wallet management
* [Overview all Wallets](#overview-all-wallets)
* [Overview all Categories](#overview-all-categories)
* [Create a new Wallet](#create-a-new-wallet)
* [Create a new Category](#create-a-new-category)
##### Transaction tracking
* [Overview all Transactions](#overview-all-transactions)
* [Add Transaction](#add-transaction)
* [Add recurring Transactions](#add-recurring-transactions)
##### Expense analysis
* [Overview all Transactions of a Wallet](#overview-all-transactions-of-a-wallet)
* [Overview all Transactions of a Category](#overview-all-transactions-of-a-category)
* [Overview recurring Transactions](#overview-recurring-transactions)
##### Friend management
* [View friends](#view-friends)
* [Add a friend](#add-a-friend)
* [View all Transactions with a friend](#view-all-transactions-with-a-friend)

# 1. User management
## 1.1 Register
### Problem
I want to create an account for the app.
### Solution
I have to open the app and press "Create your account!". There I can then enter my email as well as the password I want to set. For safety purposes I have to repeat my password. 
After clicking on "SIGN UP" my account will be created.
![Two variants of Login field](imagesForMockUp/LoginField.png) 

## 1.2 Login
### Problem
I want to log into my app with an already existing account.
### Solution
I have to open the app. Then I have to enter my credentials (email and password).
After clicking on "LOGIN" I will be logged into my account.

![Image of SignUp-Page](imagesForMockUp/SignupPage.png)

## 1.3 Logout
### Problem
I want to log out of my account.
### Solution
I have to navigate to the account overview, by clicking on the first icon in the navigation bar. Then I have to click on "LOGOUT".

![Image of Account page](imagesForMockUp/Account.png)

# 2. Wallet management
## 2.1 Overview all Wallets
### Problem
I want to see an overview of all Wallets.
### Solution
After [logging in](#login) I have to navigate to the Wallet overview, by clicking the second icon in the navigation bar. 

![Image of Wallets page](imagesForMockUp/Wallets.png)

## 2.2 Overview all Categories
### Problem
I want to see an overview of all Categories.
### Solution
After [logging in](#login) I have to navigate to the Category overview, by clicking the fourth icon in the navigation bar.

![Image of Categories overview page](imagesForMockUp/Categories.png) 

## 2.3 Create a new Wallet
### Problem
I want to create a new Wallet.
### Solution
After getting to the [overview of all Wallets](#overview-all-wallets) I have to click on "NEW".


![Image of Wallet detail page](imagesForMockUp/Wallets.png)

This opens a new page.

![Image of New wallet page](imagesForMockUp/New%20Wallet.png)

Now I can enter the title and the starting amount. Then I have to decide wether this wallet should contain stocks or just be normal, by ticking the "is stock wallet"-box. In the end I just have to click "SAVE". 

## 2.4 Create a new Category
### Problem
I want to create a new Category.
### Solution
After getting to the [overview of all Categories](#overview-all-categories) I have to scroll down and then click on "NEW".

![Image of Categories overview page](imagesForMockUp/Categories.png)

This opens a new page.

![Image of New category / category edit page](imagesForMockUp/New%20Category.png)

Now I can enter the title and select my favorite icon. In the end I just have to click "SAVE".

# 3. Transaction tracking
## 3.1 Overview all Transactions
### Problem
I want to see all my Transactions.
### Solution
After [logging in](#login) I will already be on the overview page for my latest Transactions. I can also get here, by clicking on the third icon of the navigation bar. All my Transactions are displayed here.

![Image of Latest transaction page](imagesForMockUp/LatestTransactions.png)

## 3.2 Add Transaction
### Problem
I want to add a Transaction.
### Solution 
Whenever I can see Transactions in a list([Category](#overview-all-transactions-of-a-category), [Wallet](#overview-all-transactions-of-a-wallet) or [General](#overview-all-transactions)), I can click on "NEW". On the newly opened page I can enter all the important data. In the end I have to click on "SAVE".

## 3.3 Add recurring Transactions
### Problem
I want to add a recurring Transaction.
### Solution
After getting to the [recurring Transaction overview](#overview-recurring-transactions) I have to click on "NEW". A new page will open, where I then have to add all the important information.

# 4. Expense analysis
## 4.1 Overview all Transactions of a Wallet
### Problem
I want to see all Transactions of a selected Wallet.
### Solution
After getting to the [overview of all Wallets](#overview-all-wallets) I have to click on the Wallet I want to see closer.

![Image of Wallet detail page](imagesForMockUp/Wallet%20Detail.png)

## 4.2 Overview all Transactions of a Category
### Problem
I want to see all Transactions of a selected Category.
### Solution
After getting to the [overview of all Categories](#overview-all-categories) I have to click on the Category I want to see closer.

![Image of Category detail page](imagesForMockUp/Category%20Detail.png)

## 4.3 Overview recurring Transactions
### Problem
I want to see all my recurring Transactions.
### Solution
After [logging in](login) I have to navigate to the account overview, by clicking on the first icon in the navigation bar.

![Image of Account page](imagesForMockUp/Account.png)

# 5. Friend management
## 5.1 View friends
### Problem
I want to see a list of all my friends.
### Solution
After [logging in](#login) I have to navigate to the friend overview, by clicking the fifth icon in the navigation bar. 

![Image of Friends overview page](imagesForMockUp/Friends.png)

## 5.2 Add a friend
### Problem
I want to add a new friend.
### Solution
After arriving in the [friends overview](#view-friends) I have to click on "NEW". There I have to enter their name. 

## 5.3 View all Transactions with a friend
### Problem
I want to view all my Transactions with a selected friend.
### Solution
After arriving in the [friends overview](#view-friends) I have to click on the friend. Afterwards I arrive at the list, which displays all my transactions with the friend.

![Image of Friend detail page](imagesForMockUp/Friend%20Detail.png)