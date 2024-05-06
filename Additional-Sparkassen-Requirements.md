# Overview
As an additional task to complete in university, we got the request to implement a new main feature. We want to summarise this feature on this site and which things have to be considered or changes fundamentally.

## Big disclaimer
The following explanations are made under the assumption that all legal obligations have been clarified. This will take a lot of time and detailed effort, as a mistake in the legal area can cost us a lot of money or the existence of our application.

As we handle the transfers of money, we have to look into the fact if we are classified as a bank then. This could happen because we are able to send and receive money on behalf of the user. The classification as a bank would mean a lot of restrictions, mandatory financial reports and other time consuming tasks, that could lead to a slower development of this feature.

We think it would be the best to hire a lawyer that can advise us in our strategic decisions. Until then, the following thoughts are only theoretical and do not consider the state of the law for our application.


### Pay by Sparkasse Card
We have observed that the Sparkasse has launched a new [card](https://www.ostsaechsische-sparkasse-dresden.de/de/home/privatkunden/kreditkarte/sparkassen-card-visacard-debitkarte.html#:~:text=Hol%20dir%20bis%20zum%2018,vor%20Ablauf%20deiner%20bisherigen%20Karte!&text=Mit%20Ihrer%20neuen%20Sparkassen%2DCard%C2%B9,bargeldlos%2C%20kontaktlos%20und%20sogar%20mobil.) for their customers to pay with different advantages. What we want to do now is to make it possible to store the card in our application. This way our users can pay their debts to their friends using the Sparkassen card directly inside the application, without the need of an external transaction that has to be entered manually. Besides paying debts that are already registered in the system, it should be possible to just transfer money to friends in a PayPal-like way. For that transaction, we can create the corresponding transaction entries in our system automatically, so the transferred money is visible for both users in the app when the bank transfer is finished. 
Another feature that can be implemented is the automatic import of transaction data from the card, so expenses by the users can be added and categorized without the need of entering it. For that, we thought of a system that detects expenses from the card and offers to add them with one click.

### Requirements to make this work
- close work together with the Sparkasse to get the different required things
- API to get transactional data from the Sparkasse
- API to transfer money from the Sparkassen Karte
- data model changes to save account numbers
- webhook that the Sparkasse can call after a new transaction
- ... WIP


### Example flow
#### Expense alone
1. Alice goes shopping and buys groceries in a super market of her choice. She spends 23.16€ with her Sparkassen Card.
2. Alice gets a notification that a new expense has been made and if she wants to add it to the application. This is done at the next start of the app. The amount Alice spent is entered automatically and Alice only needs to pick the category.
3. A new expense is created in the background, that takes the money from the Sparkassen wallet and adds it to the selected category. Besides that, the kind of expense Alice made is saved with the chosen category, so the next time Alice shops at the super market of her choice, the category is preselected.

#### Expense with other people
1. Alice buys cinema tickets for her and Bob for 20€, so each ticket costs 10€. Alice and Bob are both registered users and Alice is a customer of the Sparkasse and has stored her Sparkassen Card within in our application.
2. Alice accepts the request to add the expense automatically and the expense with 20€ is created.
3. As Alice did not spend 20€, but only 10€ she creates a transaction in Bob's name. For that, an entry that Bob needs to pay 10€ to Alice is created for Bob, which he can display in the application.
4. Bob sees the debt he has to pay to Alice and clicks on 'Pay with Sparkassen Card'. That triggers the payment in the background, and the transfer from Bob to Alice is made automatically. That creates the compensation transaction for Alice and for Bob and everybody is happy as all debts have been settled. Bob has to accepts the transaction recommendation and can edit the category if he wishes, so that the spent money is allocated to the correct category. The compensation transaction for Alice is created automatically, as she already entered the category in the beginning.

## Technical considerations
This is WIP. We will add these after we have clarified all of the above requirements correctly.
