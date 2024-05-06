## Overview
As an additional task to complete in university, we got the request to implement a main new feauture. We want to summarize this feature on this site and which things have to be considered or changes fundamentally.

### Pay by Sparkasse Card
We have observed that the Sparkasse has launched a new [card](https://www.ostsaechsische-sparkasse-dresden.de/de/home/privatkunden/kreditkarte/sparkassen-card-visacard-debitkarte.html#:~:text=Hol%20dir%20bis%20zum%2018,vor%20Ablauf%20deiner%20bisherigen%20Karte!&text=Mit%20Ihrer%20neuen%20Sparkassen%2DCard%C2%B9,bargeldlos%2C%20kontaktlos%20und%20sogar%20mobil.) for their customers to pay with different advantages. What we want to do now is to make it possible to store the card in our application. This way our users can pay their debts to their friends using the Sparkassen card directly inside the application, without the need of an external transaction that has to be entered manually. Besides paying debts that are already registered in the system, it should be possible to just transfer money to friends in a PayPal-like way. For that transaction, we can create the corresponding transaction entries in our system automatically, so the transferred money is visible for both users in the app when the bank transfer is finished. 
Another feature that can be implemented is the automatic import of transaction data from the card, so expenses by the users can be added and categorized without the need of entering it. For that, we thought of a system that detects expenses from the card and offers to add them with one click.

### Requirements to make this work
- close work together with the Sparkasse to get the different required things
- API to get transactional data from the Sparkasse
- API to transfer money from the Sparkassen Karte
- 
- data model changes to save account numbers


### Example flow
#### Expense with other people
1. Alice buys cinema tickets for her and Bob for 20€, so each ticket costs 10€. Alice and Bob are both registered users and Alice is a customer of the Sparkasse and has stored her Sparkassen Card within in our application.
2. Alice accepts the request to add the expense automatically and the expense with 20€ is created.
3. As Alice did not spend 20€, but only 10€ she creates a transaction in Bob's name. For that, an entry that Bob needs to pay 10€ to Alice is created for Bob, which he can display in the application.
4. Bob sees the debt he has to pay to Alice and clicks on 'Pay with Sparkassen Card'. That triggers the payment in the background, and the transfer from Bob to Alice is made automatically. That creates the compensation transaction for Alice and for Bob and everybody is happy as all debts have been settled.













