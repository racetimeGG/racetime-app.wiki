Are you a category owner/moderator? If so, this page is your reference guide for managing your racing community. Remember, you can always get help in the racetime.gg Discord server.

If you're a category owner, check out the section on [Category management](#category-management). If you're a moderator, you should take a look at [Moderating a category](#moderating-a-category).

## Category management

Categories may be managed by their current owner by clicking the relevant button on the category's main page.

### Edit category

When editing the category, owners can change basic details about the category such as its name and short name, the box-art image displayed. From the manager, it is also possible to change the category goals, the sidebar information, add and remove moderators, change ownership and manage bots.

Note that it is not possible to change the landing URL of an existing category.

#### Category info

Category info will appear in the sidebar on the category home page, next to the list of races. Category owners may use this space as they see fit, within reason.

When setting category info, some good things to include are:

* Details on the available goals and their requirements
* Category-specific rules (or exceptions)
* Links to useful resources, such as your community Discord server

Avoid including things that are not relevant or too volatile, such as:

* Best times, current world record, or PBs
* Self-promotion (e.g. links to Twitch channels)
* Encyclopaedic or historical information (unless it's directly relevant to current races)

The info section uses HTML, so make sure to use markup appropriately. If you're not sure what to do, you can ask in the racetime.gg Discord for help.

The following HTML tags are allowed in category info:

* `<a>` (hyperlinks)
  * `href` and `title` attributes are allowed
  * The `href` may not use the `javascript:` protocol
* `<b>`/`<em>`/`<i>`/`<s>`/`<u>`/`<string>` (inline formatting)
* `<h3>`/`<h4>`/`<h5>`/`<h6>` (headings)
* `<p>` (paragraph blocks)

Aside from `<a>`, none of the above tags may have any attributes.

### Manage goals

A category must always have at least one active goal. Category owners may adjust what goals are available at any time, however this will not affect completed races, or races that are currently ongoing.

The list of goals can include anything, and each goal will have its own leaderboard. Always consider carefully how to organise the category's goals, as once a race has been recorded for a goal it won't be possible to move the result to another leaderboard.

### Adding and removing emotes

Each category may have up to 50 emotes at any one time. Owners may add or remove emotes from their category on the relevant management page. Emotes must use CamelCase names, begin with a capital letter, and be under 16 characters.

There are currently no global emotes and emotes are not shared between categories (but multiple categories may use the same emote name/image).

All emotes must be under 16kb in size. We recommend using optimized PNG images for this purpose. Animated emotes are allowed, so long as they are within the size limit. Emotes are always displayed at 22x22 pixels, but you can upload larger images for retina support.

### Adding and removing owners

Each category may have up to 5 active owners. Each owner has full administrative control over the category, including the ability to add/remove other owners, so take care who you trust with this authority.

A category must always have at least one owner. Note that if you remove your own ownership of a category, you will not have any access to the management pages. Be careful when assigning or changing category ownership!

If your category is in need of more than the default 5 owner limit, get in touch with the staff team.

In the case of disputed ownership or if you wish to adopt a category that has no owner, contact site staff via Discord. However, it is generally a good idea to resolve any disputes within your own community first, to ensure consensus for everyone participating in your races.

### Adding and removing moderators

You may have up to 10 active moderators for your category, and you may update the moderator list whenver you want from the relevant management page. Moderators have the ability to look after races in your category, but they cannot access the management system.

If your category is in need of more than the default 10 moderator limit, get in touch with the staff team.

### Manage bots

See the page on [category bots](Category-bots) for more information.

## Moderating a category

Category moderators have a number of abilities to control races. The category owner is automatically a moderator, and can promote/demote other users to moderate the category as well.

### Monitoring races

Moderators can monitor any race in their category. This includes editing races before they start, inviting/removing users, and so on.

### Entrant disqualification

Moderators may disqualify any race entrant who breaks the site [rules](Rules), fails to complete the race goal or otherwise is ineligble to complete the race. Moderators can also un-disqualify an entrant if there is a mistake. DQ/un-DQ is available from when the race timer starts. You will not be able to DQ/un-DQ entrants after a race is recorded, or one hour after an unrecorded race finishes, or when a race gets cancelled - whichever situation is reached first.

### Chat moderation

Moderators may delete messages or purge users from chat in any active race. To do so, click the "Toggle moderator action" button (an `!` exclaimation mark) located beneath the chat section, on the left.

![](https://raw.githubusercontent.com/wiki/racetimeGG/racetime-app/chat-mod.png)

This will add moderator actions to all applicable chat messages. Click the bin/trash icon to delete a message. Click the 🚫 icon to purge a user from chat, which will delete *all* messages they have sent. You can also delete messages sent by chat bots, but you cannot remove system messages.

When a moderator deletes something, all other moderators in the room will get a system message about the deletion. Moderators may click on the "\<message deleted\>" link in order to view a deleted message. Note that if you refresh the page, deleted messages will be completely removed from chat.

Using the `.log` [command](Help-and-support#chat-commands) to get a chat log download will include deleted messages if you are a moderator (don't worry, the same link will not show deleted messages to ordinary users).

Once a race has concluded and the result recorded, chat messages can no longer be removed by moderators. Get in touch with site staff if you need to remove something from a recorded race.

### Recording finished races

Once a race finishes, if it meets the criteria for recording then any moderator may choose to either record the result, or unrecord the race. Controls to do this appear at the bottom of the entrants list on the race page.

When a race result is recorded, the room is finalised and the results of the race will be immediately used to recalculate user rankings on the relevant category leaderboard.

If a race is unrecorded (or not recordable in the first place), it will not be used in rankings. However, the race will still appear under "past races" on the category page.

A race that has a custom goal set, or which has the "recordable" option unticked by one of the race monitors will not be available for moderators to record.

Races that are cancelled before they finish, or in which all entrants forfeit will not be recorded.

## Beta features

The following features are currently only available if a category owner manually opts-in to using them. At the moment, they have not been thourougly tested and so aren't recommended unless you're prepared for things to possibly go a bit wrong. Please read the whole section below before deciding to enable any of these features. If you have questions, contact us on Discord.

### Hidden entrants

Enabling this will allow races to be created in "hidden entrants" mode. Entrant identities will be anonymised with pseudonyms until the race is complete.

Under this mode, pre-race and mid-race chat will be automatically disabled. Only race monitors/moderators will be able to post in chat. 

Once the race is completed, entrant identities will be revealed and the race can be recorded as normal. If a user undoes their finish after this, the race will stay un-anonymised.

Races with hidden entrants have their spectator page disabled. You can still see which entrants have a live Twitch stream, but you cannot see their channel identity. If the race requires streaming, entrants must still go live before they ready up.

Important limitations:
* Chat messages are **not anonymised**. Only monitors/moderators can post in chat with this setting enabled, but if they do so their identity will be shown (but will not be linkable to any entrant in the race). If you are a monitor/mod, be careful using chat.
* Similarly, monitor and mod actions like enabling stream override will identify the monitor/mod in question.
* It is technically possible via inspecting source code for race monitors and moderators to identify entrants if they go looking hard enough. Because of this limitation, you will need to operate an honour system of sorts, at least for now.
* This feature is not compatible with team races.

### 1v1 ladder races

Enabling this will allow races to be created in 1v1 ladder mode. This mode introduces a number of changes.

When entrants join the room, they will not be able to ready up, and the race will not automatically start at any point. Once the race is ready to begin, a monitor (or bot) will enact the "Partition" action, which replaces the usual "Force start".

Partitioning will close down the original race room, and create a set of anonymised 1v1 race rooms for each chosen pair of entrants. Pairing is done automatically based on current rank (or randomly if there is no ranking data). Entrants will be automatically redirected to their race room.

If the room has an odd number of entrants joined at time of partitioning, the entrant who most recently joined will be automatically removed before pairings are made.

Once the partitioning is done, entrants must complete their race, they will not be allowed to quit.

The 1v1 rooms are automatically unlisted and anonymised (see "hidden entrants" above) even if the original race room is not. All other settings are inherited from the original race room.

Each 1v1 race room can be recorded individually. The original race room will be in a cancelled state.

Important limitations
* The same limitations listed above for hidden entrants applies to the individual 1v1 race rooms this mode creates.
* This feature is not compatible with team races.