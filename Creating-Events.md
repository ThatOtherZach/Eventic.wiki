# Crating Events on Eventic
Click the big "Create Event" button on the home page. If you're not logged in, it will tell you to log in with a magic email link.

## Sign Up, Log In
Eventic uses magic email links sent to you when you sign up and log in. You'll need to confirm your email address and at this time there are some limits as to how many can be sent at once. So if you don't get in, sorry. Open the login page, submit your email, and when the email shows up, click the link to log in. That's it. Easy.

## Event Fields & What They Do
* **Event Name** - Name of the event. Required and read-Only on save. Choose wisely.
* **Featured Image** - The main image of the event. Can be left empty for a standard ticket design. Read-only on save.
* **Contact Details** - Only shown to ticket holders on their ticket page. Can be edited at any time.
* **Description** (5,000 characters) - Tell the community about your event. Can be edited at any time.
* **Venue Location** - Quasi-required. You should fill in the first field, any value will do. City and Country fields will be used for additional filtering on the site.
* **Map** - Optional. Tell the community where exactly the event is. When selected, you'll be able to use the "Geofence" feature and location lock tickets.
* **Starts on, Start Time** - Required. Tell the community when the event is. Read-Only on save.
* **Ends on, End Time** - Optional. Tell the community when the event ends. Read-Only on save.
* **Timezone** - While not required, it does help.
* **Global Sync** - Optional. Allows (or should allow) your event to move with the sun, allowing your event to open at 4pm EST and 4pm MT as the clock ticks. Low key kind of untested at this time.

## Tickets & Ticket Pricing
Arguable the most confusing so lets lay it down real easy. Every account has a "Ticket" balance, when you create an event, you'll need tickets for your attendees. The total number of tickets can be set in this section.
* **Ticket Price ($)** - Optional. Leaving this as $0.00 will list your event as "Free". 
* **Tickets** - How many people are going? Required, minimum value of 2 and a max of 5,000. 
* **Surge Pricing** - Optional toggle, will engage the surge pricing on your base ticket price. Minimum value of $1.00.

## Payment Processing
The fun stuff the big boys don't want you to have for free, and here it is! This will allow users to easily click a button on the ticket page to begin a cryptocurrency transaction. Select a crypto, insert your address and we'll compose the transaction for your ticket holders so they just need to tap a button and hit send, which will send the payment to the provided address. No fees, just direct payments, 100% revenue collection.
* **Payment Method** - Select a payment method (Ethereum, USDC, Bitcoin only)
* **Wallet Address** - Provide the wallet address you want to get payments from ticket holders.

Note: You'll notice there is a ticket charge for this feature, this is a one time fee setup fee. Sorry but I have to eat. This feature cannot be turned off once turned on and the address field will be READ-ONLY after event creation... So don't mess up.

## Additional Options
Fun stuff to add on to your tickets if you like.
* **Early Validation** - Allow a ticket holder to validate their ticket X time before the event. Read-Only after creation.
* **Ticket Type** - Allow a ticket holder to re-enter the event using the same ticket. Read-Only after creation.
* **Private Event** - This makes your event private and only accessible via a URL. Private events lose some functionality like boosts. Once enabled, it cannot be disabled.
* **Limit Ticket Sales** - Prevent scalpers and enforce a one ticket to one account policy.
* [**P2P Validation**](https://github.com/ThatOtherZach/Eventic/wiki/Wet-&-Wild-Combinations#peer-to-peer-validation-mode) - The fun chaos element. Allow any ticket holder to validate another ticket holder. Once enabled it cannot be turned off, turning it on exposes the voting feature.
* [**Voting**](https://github.com/ThatOtherZach/Eventic/wiki/Wet-&-Wild-Combinations#voting-mode) - Allow ticket holders to vote for each other! Once validated, they can then use their unique codes to vote for another attendee. Winner gets a golden ticket special effect. Once enabled it cannot be turned off. Low key remains untested this time.
* [**Geofence**](https://github.com/ThatOtherZach/Eventic/wiki/Wet-&-Wild-Combinations#geofence) - If you selected a point on the map this feature will appear. This will enforce a geo-location requirement for validation, which means you and your ticket holders will need to be within 300 meters of the map pin. When enabled, it cannot be turned off.
* [**Treasure Hunt**](https://github.com/ThatOtherZach/Eventic/wiki/Wet-&-Wild-Combinations#treasure-hunt) - More fun stuff! This will allow you to give out or hide a secret code "ColorNoun" which will instantly validate the ticket and add it to a users account. Kind of like geocaching, and also low key untested. 

## Ticket Preview
This is how your ticket will look... Neat!

## Special Features
These are additional bonus features you can turn on or off, but once the event is created these settings will be read only.
* **Golden Tickets** - Makes tickets appear with a golden effect, you can determine how many appear, but only half of the number of tickets for your attendees can be golden. Can't be disabled.
* **Special Effects** - There's color effects for the month and a few others for days of the year, all randomly assigned if turned on. Users can "Charge" their ticket for better odds. Can't be disabled.
* **Custom Sticker** - Add a floating GIF to your tickets and assign a probably percentage. "Charged" tickets will get better odds for sticker assignment. Can't be disabled.

## Digital Collectables
Ah the dirty word... These are NFT's which can be turned on at the event organizers discretion and the ticket holder is under no obligation to mint unless they really want to. Minting costs between 12 and 15 tickets and users will pay the gas fee to broadcast it to the network (~$0.10 to ~$0.50 avg.). NFT's are deployed to the Base L2 network (Ethereum), and the user will see them on the account page. Please note that this feature is highly optional and not required to use the app. It's also very experimental at this point and currently disabled for end users till I'm a bit more confident in the implementation. 

