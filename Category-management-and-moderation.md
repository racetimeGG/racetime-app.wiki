Are you a category owner/moderator? If so, this page is your reference guide for managing your racing community. Remember, you can always get help in the racetime.gg Discord server.

If you're a category owner, check out the section on [Category management](#category-management). If you're a moderator, you should take a look at [Moderating a category](#moderating-a-category).

## Category management

Categories may be managed by their current owner by clicking the relevant button on the category's main page.

### Edit category

When editing the category, owners can change basic details about the category such as its name and short name, the box-art image displayed. From the manager, it is also possible to change the category goals, the sidebar information, add and remove moderators, transfer ownership and manage bots.

Note that it is not possible to change the landing URL of an existing category.

#### Goals

A category must always have at least one active goal. Category owners may adjust what goals are available at any time, however this will not affect completed races, or races that are currently ongoing.

The list of goals can include anything, and each goal will have its own leaderboard. Always consider carefully how to organise the category's goals, as once a race has been recorded for a goal it won't be possible to move the result to another leaderboard.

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

### Adding and removing moderators

You may have up to 10 active moderators for your category, and you may update the moderator list whenver you want from the relevant management page. Moderators have the ability to look after races in your category, but they cannot access the management system.

### Transferring ownership

If you no longer wish to be the owner for a category, you can transfer it to another user. Make sure you have the correct name of the person you wish to transfer to, as this action will **remove** your own access to manage the category, and cannot be undone unless the new owner transfers the category back to you.

In the case of disputed ownership or if you wish to adopt a category that has no owner, contact the site admins via Discord. However, it is generally a good idea to resolve any disputes within your own community first, to ensure consensus for everyone participating in your races.

### Manage bots

See the page on [category bots](Category-bots) for more information.

## Moderating a category

Category moderators have a number of abilities to control races. The category owner is automatically a moderator, and can promote/demote other users to moderate the category as well.

### Monitoring races

Moderators can monitor any race in their category. This includes editing races before they start, inviting/removing users, and so on.

### Entrant disqualification

Moderators may disqualify any race entrant who breaks the site [rules](Rules), fails to complete the race goal or otherwise is ineligble to complete the race. Moderators can also un-disqualify an entrant if there is a mistake. DQ/un-DQ is available from when the race timer starts. You will not be able to DQ/un-DQ entrants after a race is recorded, or one hour after an unrecorded race finishes, or when a race gets cancelled - whichever situation is reached first.

### Recording finished races

Once a race finishes, if it meets the criteria for recording then any moderator may choose to either record the result, or unrecord the race. Controls to do this appear at the bottom of the entrants list on the race page.

When a race result is recorded, the room is finalised and the results of the race will be immediately used to recalculate user rankings on the relevant category leaderboard.

If a race is unrecorded (or not recordable in the first place), it will not be used in rankings. However, the race will still appear under "past races" on the category page.

A race that has a custom goal set, or which has the "recordable" option unticked by one of the race monitors will not be available for moderators to record.

Races that are cancelled before they finish, or in which all entrants forfeit will not be recorded.