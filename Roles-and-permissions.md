This page explains how various roles work on the site and what permissions are granted to users with each role.

Superusers/Staff can typically perform any action.

## Category owner

Each category may have up to 5 owners and must always have at least one active user as an owner.

Category owners can:

* Edit category information
  * This includes the name, box art, info sidebar, goals and leaderboads, and whether races in the category require entrants to stream
* Add or remove other category owners
* Add or remove category moderators
* Add or remove category emotes
* Authorize and de-authorize category bots
* View the category audit log (logs any previous changes made to the category)
* Perform any action that category moderators can perform

## Category moderator

Each category on the site may have a number of moderators (set by the category owner), typically up to a maximum of 10 moderators.

Category moderators can:

* Record (and unrecord) finished races
  * When a race is recorded, user rankings will be updated for the relevant category leaderboard
* Disqualify (and un-disqualify) entrants from a race
  * DQs are only possible if the race has not yet been recorded. For unrecordable races, DQs are possible up to 1 hour after the finish time
* Change the streaming requirement for individual races (overriding the default set by the category owner)
* Override the streaming requirement for individual race entrants (entrant can ready up without a stream online)
* Perform any action that race monitors can perform

## Race monitor

Each individual race may have one or more race monitors. The user who opened the race room is always a monitor, and other monitors can be added while the race is ongoing.

Monitors do not need to be race entrants, however they will need to join the room initially since the "promote to monitor" button appears on the entrants list.

Race monitors can:

* Change race between open and invitational states
* Add or remove other race monitors (excluding the user who opened the room)
* Accept and reject user requests to join the race (for invitational races)
* Invite a user to join the race
* Remove entrant from the race (prior to the countdown)
* Force entrant to be not ready
* Force start the race
  * All entrants that have not readied up will be removed from the race
* Cancel the race
* Send chat messages at any time while the race is ongoing
  * This overrides other chat restrictions (e.g. disallowing mid-race chat)
* Use [group chat mentions](/Help-and-support#chat-mentions)
* ~~Create a rematch race based on a completed race~~ (see [#49](https://github.com/racetimeGG/racetime-app/issues/49))