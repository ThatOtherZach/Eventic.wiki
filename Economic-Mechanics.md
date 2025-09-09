# Introduction
Make a boring meetup page? Hell no. 

## Tickets
The app uses a basic internal accounting ledger to track ticket balances in the app. Tickets are effectively a kind of "database action points" system which was required to reduce spam and later, influence reputations, but we'll get to that later.

### Things That Cost Tickets
* **Creating an event** - You'll be debited the number of attendees plus the cryptocurrency payment integration if you enable it.
* **Boosting an Event** - Any ticket holder can boost an event. The number of tickets is determined by demand, there are only 100 slots for events to be boosted into. First in first out, but for double the price you can force your way in. 
* **Adding Capacity** - If you have five tickets in your balance, you as an event owner, can add five more attendees to an event you created.
* **Charging Tickets** - As a ticket holder, if you want to increase the odds of Special Effects, you can do so for three tickets.
* **Negative Rating** - If you rate an event with a thumbs down, this will debit you one ticket. You can switch your vote for free, the debit only occurs once.

### Things That Give Tickets
* **Signing Up** - Get 10 tickets for free as a new user.
* **Buy a Pack** - On the Account page, you can buy packs of tickets from Mini to Wumbo. Dynamically priced, see Reputation.
* **Positive Ratings** - If you rate an event positively, you'll be credited a ticket for doing so. Nice.
* **Daily Claims** - Well, kind of daily. Every 12 hours you can claim two tickets for free on your Account page.
* **Secret Codes** - Can be entered on the Account page. These are hidden in places and if you find one, you'll get a certain number of tickets.
* **Hunt Codes** - These are entered in the same place as the Secret Codes on the Account page, if you find and enter a hunt code you'll get two tickets for the effort.

### Things That Are Free
* You can **RVSP to any event** as an attendee for free.
* You can use the site to **host small events** with the daily claimed tickets for free.
* You can validate or **get validation from others** for free.

The key thing to remember here is that Tickets are ultimately used for actions on the platform which help economically reward and punish event creators as well as control spam and bad actors from creating too many events. Or at least that was the idea.

Tickets, as counted in the users balance on the Account page are **not redeemable for cash** and have no value outside of the Eventic platform. If anyone tells me to use a token or some other crypto I'm going to ask you to leave.

## Reputation
The ratings system will calculate a reputation score and badge for the event creator. This will not stop them from creating events, rather make it slightly more expensive to do so. The general idea is that if an event was good for attendees, they should positively rate the creator. More positive ratings means the creator gets up to a 30% discount on tickets when they buy a pack. 

But there's a trick. I know reputations shouldn't be set in stone, people can and often do change, especially if its economic for them to do so. Reputation ratings are tied to events and when the event is ultimately deleted in 69 days, the ratings will be deleted as well, resetting the creators rank. This way good hosts are rewarded for their actions, bad hosts are punished with a lower discount and the crowd ultimately drives ticket demand as well which keeps the whole system (ideally) somewhere in the middle, rewarding both parties at the same time. Nice.

### Ticket Pack Discounts
Discounts are determined by the amount of tickets purchased, if you have a good reputation you'll get a discount on ticket packs. Ticket demand does factor into these prices. The aim with this kind of design is to encourage events on low demand days and discourage too many events on high demand days. You can see some stats on the `/sys/nerd` page.

## Ticket Demand Mechanic
There is a form of "gentle inflation" present in the ticket economy. In short, ticket packs will vary in price depending on ticket demand on the app. There is a minimum and a maximum price per ticket so inflation is capped to a certain degree between ~$0.23 and ~$0.32. Validated tickets are removed from circulation where as unvalidated tickets are returned to the event creator when the event is deleted. This and the boost feature provide some downward pressure on ticket demand as they are used to create and boost events. Other actions like "charging" a ticket for better special effect odds, or giving a negative rating also consumes tickets, just not the the same extent. 
