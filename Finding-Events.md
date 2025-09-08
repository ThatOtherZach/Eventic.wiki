# Introduction 
When a creator makes an event, depending on the enabled features this will generate a nice color bar at the bottom of the ticket. This just shows what features were enabled and looks pretty. They also act as shortcuts across the app.

### Missions
Mission Events are currently an admin only function. These are more or less "sponsored" events which the Eventic team (me) will create on occasion to test features or other stuff. Eventually this feature will be opened up to other users with a sufficient reputation score, but as this is still in beta - I have no idea what that score could be. TBD.

## Finding Events
The browser and URL acts as your search bar.
* `/featured` - If you boosted an event, it will appear in this list that can be accessed from the home page.
* `/type/Mission` - Returns all the mission events. You can swap the "mission" part or any other event type below.
* `/CITY` or `/COUNTRY` - Returns all the events for that CITY or COUNTRY. If you just placed a value in the Venue field such as "Everywhere", you'd find those events as `/EVERYWHERE`.
* `/hashtag/HASHTAG` - Returns all the events that feature that HASHTAG in the description of the event.

This system keeps the server light and free of a search bar. If anyone tells me to add a search bar, I'll ask you politely to leave. The reason is counter to what Eventic is; it is not Meetup.com, Eventbrite, or TicketMaster, is its own unique brand of chaos and you can't simply search chaos... You just browse it. If you can't find what you're looking for, that's an opportunity to create it. Light the fire.

## Event Types
These badges are present on each of the event details page and when clicked will take you to the list page for those events.
* **Mission** (`/type/mission`) - Currently Eventic admin only.
* **Surge Pricing** (`/type/surge`) - Event creator has turned on surge pricing.
* **Golden Tickets** (`/type/golden`) - Tickets glow golden.
* **Special Effects** (`/type/effects`) - Other special effects apply.
* **Custom Stickers** (`/type/stickers`) - A custom image or GIF can appear on your ticket.
* **P2P Validation** (`/type/p2p`) - Anyone can validate anyone else's ticket, must have a ticket and be logged in.
* **Collectable** (`/type/collectable`) - Event creator has turned on the ability to mint a digital collectable.
* **Location Lock** (`/type/geofenced`) - Tickets can only be validated in a certain area set by GPS coordinates and verified on validation.
* **Treasure Hunt** (`/type/hunt`) - Tickets can be found in the real world and collected with a unique code.
* **Voting Enabled** (`/type/voting`) - Tickets can be used as ballots, most votes wins.
* **Multi-day** (`/type/multiday`) - Events that span more than 24 hours.


