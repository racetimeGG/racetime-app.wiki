## Introduction

Category owners may create and manage bots that have the ability to interact with race rooms. You can set up bots to send and receive chat messages, set the race information, and much more. In combination with the [public API endpoints](Public-API-endpoints), bots are a powerful tool for enhancing races for your community.

![](botexample.png)

## Creating and managing bots

Go to your category's main page and click **Manage**. From there, navigate to the **Manage bots** page, linked in the top navigation.

This page will give you the ability to set up bot clients. Your category may have a maximum of three active clients at one time. Each client must have a unique name.

Once you create a bot, its **client ID** and **client secret** will be displayed. Note down these values as you will need them to access protected actions.

### Deactivating/Reactivating

If you deactivate a bot, its client credentials along with any tokens you've generated will no longer be valid. That bot name will be retired, but any messages/interactions it previously made will remain.

You can reactivate an inactive bot at any time, this will generate new client credentials for you to use with that bot name.

## Writing bots

In the sections following this one there is a full guide as to how the bot implementation works, which you can use as the manual for implementing your own bot. You can also make use of [racetime-bot](https://github.com/racetimeGG/racetime-bot), a Python package which does most of the hard work for you. For am example of this library in use, check out [ootr-randobot](https://github.com/deains/ootr-randobot). You can adapt this example to your own needs.

If you'd rather code the bot yourself or you really don't like writing things in Python, read on!

## Getting started – Authorization flow

With your client ID and secret, you can generate an **access token**. To do so, send a HTTP POST request to the token endpoint, for example:

```
HTTP POST /o/token
Host: racetime.gg
Content-Type: application/x-www-form-urlencoded

client_id=<client ID>&client_secret=<client secret>&grant_type=client_credentials
```

For bots, `grant_type` is always `client_credentials`. Set client ID and secret to the values generated earlier. This will return a standard OAuth2 token response, for example:

```json
{
  "access_token": "<access token>",
  "expires_in": 36000,
  "token_type": "Bearer",
  "scope": "read chat_message race_action"
}
```

* **`access_token`** should be stored locally by your application.
* `expires_in` value indicates how long you can use this token for (in seconds), you will need to request a new one from `/o/token` after this period.
* `token_type` will always be `Bearer`.
* `scope` is irrelevant for bots and can be ignored.

## Connecting to a race

To connect to a race, you will first need to know its WebSocket URL. This can be retrieved in the [race detail](Public-API-endpoints#race-detail) public API endpoint (see `websocket_bot_url`). You will typically want to use the [category detail](Public-API-endpoints#category-detail) endpoint to find open race rooms.

An exmaple URL might be `/ws/o/bot/clean-pacman-8175`. In which case, you'll need to connect to `wss://racetime.gg/ws/o/bot/clean-pacman-8175`.

### Passing in the token

You can pass the access token value in two ways:

1. **Authorization header** – if your client has the ability to send HTTP headers when connecting via WebSocket, this is the preferred method. Add a HTTP request header like `Authorization: Bearer <token>`, replacing <token> with your generated access token.
1. **Query string** – if you cannot pass in HTTP headers, supply the token as a query string parameter instead, e.g.  `wss://racetime.gg/ws/o/bot/clean-pacman-8175?token=<token>`.

**Note:** if your token has expired, you will need to reconnect to the WebSocket in order to supply a new one.

### Connection succeeded

If you've done everything right, you'll be connected to the race room and should immediately receive a [race.data](#racedata) message giving you up-to-date info about the race. You can then continue to listen for more messages, and start sending your own actions as well.

## Receiving messages

Messages will be delivered as long as you keep the WebSocket open. There are several possible message types.

### `chat.history`

This is sent in response to a [gethistory](#gethistory) action (see below). It contains all pinned messages and the 100 most recent chat messages, as an array of objects.

Example message:
```
{
  "type": "chat.history",
  "messages": [
     {"id":"xa2wrRW32bl48fJq", ...},
     {"id":"g6Kem5bewJfG3ds2", ...},
  ]
}
```

Each message object is formed in the same way as [chat.message](#chatmessage) below.

### `chat.message`

This is sent in real-time whenever a new chat message is sent to the room. Chat messages may be from a user, a bot (including yourself!), or from the system.

A system message typically indicates the race data has changed, and will be followed with a [race.data](#racedata) message shortly after.

Example message:
```
{
  "type": "chat.message",
  "message": {
    "id": "<string>",
    "user": { <user info object> },
    "bot": "<string>",
    "direct_to": { <user info object> },
    "posted_at": "<iso date string>"
    "message": "<string>",
    "message_plain": "<string>",
    "highlight": <bool>,
    "is_dm": <bool>,
    "is_bot": <bool>,
    "is_system": <bool>,
    "is_pinned": <bool>,
    "delay": "<iso duration string>",
    "actions" { <action objects> }
  }
}
```

#### Field breakdown

* `id`: A unique identifier for this chat message.
* `user`: [User data](Public-API-endpoints#user-data) blob for the user who posted this message, or null if the message is from the system or a bot.
* `bot`: String name of the bot who posted this message, null if this is not a bot message.
* `direct_to`: User data for user who recieved this message as a DM. As it is not possible for bots to read DMs currently, expect this to always be null.
* `posted_at`: Date/time this message was posted (ISO 8601 date).
* `message`: The actual message.
* `message_plain`: Same as `message`, but without the formatting tokens present in some system messages that are [parsed](https://github.com/racetimeGG/racetime-app/blob/2723d335b9ddd68f178931b100b360b673f11fe5/racetime/static/racetime/script/race.js#L90-L94) by the frontend.
* `highlight`: Boolean that indicates if this message should be highlighted. Certain important system messages (such as the race starting) will be highlighted.
* `is_dm`: Boolean that indicates if this is a direct message.
* `is_bot`: Boolean that indicates if this message came from a bot.
* `is_system`: Boolean that indicates if this message came from the system.
* `is_pinned`: Boolean that indicates if this message is currently pinned.
* `actions`: Action buttons to be presented below this message, if any. For more details, see [action buttons](#action-buttons) section.

### `chat.dm`

This is sent in real-time when a direct message is available. DMs may be sent by users or bots.

It is not currently possible for bots to retrieve the contents of direct messages. However, it is also not possible for bots to receieve messages, only send them. So the main use of this event is to verify a DM you've sent has been delivered.

Example message:
```
{
  "type": "chat.dm",
  "message": "<string>",
  "from_user": { <user info object> },
  "from_bot": "<string>",
  "to": { <user info object> },
}
```

#### Field breakdown

* `message`: A unique identifier for this chat message.
* `from_user`: Minimal user data blob for the user who sent this message, or null if the message is from a bot.
  * Only `id`, `full_name`, `name` and `discriminator` fields are present in this blob.
* `from_bot`: String name of the bot who sent this message, null if this is not a bot message.
* `to`: Minimal user data blob for the user who should receive this message. Has the same fields as `from_user`.

### `chat.pin`

This is sent when an existing chat message is pinned.

Example message:
```
{
  "type": "chat.pin",
  "message": { ... }
}
```

The message object is the same as in [chat.message](#chatmessage).

### `chat.unpin`

This is sent when an existing chat message is un-pinned.

Example message:
```
{
  "type": "chat.pin",
  "message": { ... }
}
```

The message object is the same as in [chat.message](#chatmessage).

### `chat.delete`

Sent when a chat moderator deletes a single message from a user or a bot.

Note that system messages cannot be deleted.

Example message:
```
{
    "type": "chat.delete",
    "delete": {
        "id": "<string>",
        "user": { <user info object> },
        "bot": "<string>",
        "is_bot": <bool>,
        "deleted_by": { <user info object> }
    }
}
```

#### Field breakdown

* `id`: The unique identifier for the chat message that was deleted.
* `user`: [User data](Public-API-endpoints#user-data) blob for the user who posted the message, or null if the message was from a bot.
* `bot`: String name of the bot who posted the message, null if it was not a bot message.
* `is_bot`: Boolean that indicates if this message came from a bot.
* `deleted_by`: [User data](Public-API-endpoints#user-data) blob for the moderator who deleted the message.

### `chat.purge`

Sent when a chat moderator purges a user from chat. When purged, all of the user's prior messages in the race's chat room are deleted.

Bot and system messages cannot be purged.

Example message:
```
{
    "type": "chat.purge",
    "purge": {
        "user": { <user info object> },
        "purged_by": { <user info object> }
    }
}
```

#### Field breakdown

* `user`: [User data](Public-API-endpoints#user-data) blob for the purged user.
* `purged_by`: [User data](Public-API-endpoints#user-data) blob for the moderator who purged this user.

### `error`

This is sent if there's an error resulting from one of your sent actions. The errors object will indicate what went wrong.

Example message:
```
{
  "type": "error",
  "errors": [
    "Permission denied, you may need to re-authorise this application.",
    "..."
  ]
}
```

### `pong`

This is sent in response to a [ping](#ping) action (see below). It contains no data.

Example message:
```
{
  "type": "pong"
}
```

### `race.data`

This is sent when you first connect to the room, when the race data changes, or when you explicitly request it with a [getrace](#getrace) action.

Example message:
```
{
  "type": "race.data",
  "race": {
    ...
  }
}
```

The `race` object contents are the same as the [race detail](Public-API-endpoints#race-detail) endpoint contents.

## Sending messages

You can perform various actions by sending a message back through the websocket. Messages always have the same form:

```json
{
  "action": "<action>",
  "data": {"foo": "bar"}
}
```

Not all actions require you to provide data, in which case the `data` key can be omitted.

### `getrace`

Request the race information.

Example:
```json
{
  "action": "getrace"
}
```

Expected result: [race.data](#racedata) message will be sent to you following this action.

### `gethistory`

Request recent chat history.

Example:
```json
{
  "action": "gethistory"
}
```

Expected result: [chat.history](#chathistory) message will be sent to you following this action.

### `message`

Send a chat message, which will be visible to all users.

Example:
```json
{
  "action": "message",
  "data": {
    "message": "Your message goes here",
    "pinned": <bool>,
    "actions": <object or null>,
    "direct_to": <string or null>,
    "guid": "<random string>"
  }
}
```

**Note:** The `guid` field should be set to a random string for each message action you do, in order to prevent duplicate messages. This means you can re-send the same message again if you're not sure it was delivered, since if two messages arrive with the same GUID the second one will be ignored.

If `pinned` is set to true, the sent message will be automatically pinned.

If `actions` is provided, action buttons will appear below your message for users to click on. See [action buttons](#action-buttons) section for more details.

If `direct_to` is provided, it should match a user's hash ID. The message will be sent as a DM, only visible to that user. Note that DMs cannot contain action buttons or be pinned.

Expected result: Message is sent to the race room.

### `pin_message`

Pin a chat message.

Example:
```json
{
  "action": "pin_message",
  "data": {
    "message": "<hashid>"
  }
}
```

Expected result: Message will be pinned to the top of chat.

### `unpin_message`

Un-pin a chat message.

Example:
```json
{
  "action": "unpin_message",
  "data": {
    "message": "<hashid>"
  }
}
```

Expected result: Message will be un-pinned from the top of chat and put back in the main chat pane (or removed if its past the scrollback limit).

### `ping`

Ping the WebSocket.

Example:
```json
{
  "action": "ping"
}
```

Expected result: [pong](#pong) message will be sent to you following this action.

### `setinfo`

Update the race information field.

Example:
```json
{
  "action": "setinfo",
  "data": {
    "info_bot": "New race information goes here"
  }
}
```

This sets information that appears above info set by users on the site (if set). It is also possible to overwrite user-set info by supplying "info_user" as a data key (or "info", which is available for backwards compatibility).

Newlines (`\n`) are allowed in the bot info, but only use these where necessary as it will reduce available space for the entrants list.

**Note:** If you change the "info_user" field, it's highly recommended that you append to that value, rather than overwrite it, otherwise entrants may lose important information.


Expected result: Race info is updated.

### `setmeta`

Update the race `bot_meta` field.

Example:
```json
{
  "action": "setmeta",
  "data": {
    "custom_key": "You can set any data you like here",
    "rigged": false,
    "seed": {"number": 42, "string": "long"}
  }
}
```

This sets information that appears in the `bot_meta` field in the race detail JSON data. This field is not visible anywhere on the site except for API requests. It can be used to share information between bots operating in the same category, or to store race metadata in a semi-permanent fashion.

You can set any data you like, and it will be appended/merged with any existing data. The total JSON string must not exceed 2048 characters in length. You can set data fields to `null` in order to clear them.

Note that `setmeta` does a **shallow merge**, in the above example the `seed` key will be overwritten entirely, even if there was already `seed` data in the `bot_meta` field.

Expected result: Race bot meta is updated.

### `make_open`

Change the race state from invitational to open.

Example:
```json
{
  "action": "make_open"
}
```

Only works if race is in Invitational state. An error will be returned otherwise.

Expected result: Race state changes to open.

### `make_invitational`

Change the race state from open to invitational.

Example:
```json
{
  "action": "make_invitational"
}
```

Only works if race is in Open state. An error will be returned otherwise.

Expected result: Race state changes to invitational.

### `begin`

Begin the race, otherwise known as a force start.

Example:
```json
{
  "action": "begin"
}
```

This command only works if a race meets the following criteria:
* Race is in Open or Invitational state
* At least 2 entrants have joined and are ready

Expected result: Entrants who have not readied up are removed. Race countdown begins.

### `cancel`

Cancel the race.

Example:
```json
{
  "action": "cancel"
}
```

Expected result: Race is cancelled. If race had already begun, the timer stops and the result is considered anulled.

### `invite`

Invite a user to join the race.

Example:
```json
{
  "action": "invite",
  "data": {
    "user": "<hashid>"
  }
}
```

Supply a user's hash ID to invite them. This can be attained by reading incoming messages from users, or using the user search endpoint (TBC).

Race must be Open or Invitational, and user must not be in the race room already. Additionally, if the user is banned from this category, inviting them will fail.

Expected result: User is added as an invited race entrant.

### `accept_request`

Accept a request to join from a user.

Example:
```json
{
  "action": "accept_request",
  "data": {
    "user": "<hashid>"
  }
}
```

Supply a user's hash ID to accept their join request. The race data entrants list will include users who have requested to join.

Race must be Open or Invitational, and user must have a pending join request.

Expected result: Entrant state is changed to joined.

### `force_unready`

Unready an entrant who has previously marked themselves as ready.

Example:
```json
{
  "action": "force_unready",
  "data": {
    "user": "<hashid>"
  }
}
```

Supply a user's hash ID to unready them. This is provided in the race data entrants list.

Race must be Open or Invitational, and user must be an entrant who has joined and is ready.

Expected result: Entrant state is changed to not ready.

### `remove_entrant`

Remove an entrant from the race.

Example:
```json
{
  "action": "remove_entrant",
  "data": {
    "user": "<hashid>"
  }
}
```

Supply a user's hash ID to remove them. This is provided in the race data entrants list.

Race must be Open or Invitational. Bots do not have the authority to remove or disqualify users once the race has begun.

Expected result: Entrant is removed from the race.

### `add_monitor`

Add a user as a race monitor.

Example:
```json
{
  "action": "add_monitor",
  "data": {
    "user": "<hashid>"
  }
}
```

Supply a user's hash ID to add them as a race monitor.

Expected result: User is given monitor permissions.

### `remove_monitor`

Remove a user as a race monitor.

Example:
```json
{
  "action": "remove_monitor",
  "data": {
    "user": "<hashid>"
  }
}
```

Supply a user's hash ID to remove them from the race's monitors.

It is not possible to remove the race room opener as a race monitor.

Expected result: User's monitor permissions are revoked.

### `override_stream`

Override an entrant's streaming requirement, allowing them to race without a live stream.

Example:
```json
{
  "action": "override_stream",
  "data": {
    "user": "<hashid>"
  }
}
```

Supply a user's hash ID to grant them a stream override.

Expected result: User can ready up without streaming.

## Category detail (authenticated)

**URL: `https://racetime.gg/o/<category>/data`**

This is the same as the regular [category detail](Public-API-endpoints#Category-detail) and returns the same data, except it includes unlisted races in `current_races`, which are normally hidden from public view.

You must pass an authorization token to this endpoint in the form of a HTTP header, i.e. `Authorization: Bearer <token>`.

## Start and edit races

Your bot can open up race rooms and edit their details using the following two HTTP endpoints.

As with WebSocket connections, you must pass an authorization token when using these two endpoints. This should be provided as a HTTP header in the form `Authorization: Bearer <token>`.

Only HTTP POST requests are accepted. When submitting data, it is recommended that you set *all* fields mentioned below, as the default values for omitted fields are not the same as the initial values seen on the race forms the website uses.

### Start a race

**URL: `https://racetime.gg/o/<category>/startrace`**

Form data:

* `goal`: A string indicating a goal name. Goals are listed in the [category detail](Public-API-endpoints#Category-detail) endpoint.
* `custom_goal`: A string indicating a custom goal name.
  * Note that `goal` and `custom_goal` are mutually exclusive. Exactly one of these fields is **required**, and the other must be omitted.
* `team_race`: Boolean, initiates a team race instead of a regular one (default: false).
* `invitational`: Boolean, sets the race room to be invite-only if enabled (default: false).
* `unlisted`: Boolean, sets the race room to be unlised if enabled. Only allowed if the category supports unlisted rooms (default: false).
* `partitionable`: Boolean, sets the room to be a 1v1 ladder race. Only available if category is opted-in to the 1v1 ladder beta.
* `hide_entrants`: Boolean, sets the room to have anonymised entrants, and also disables pre-race and mid-race chat. Only available if category is opted-in to the anonymised races beta.
* `ranked`: Boolean, sets the race to ranked, meaning the result is recordable after completion (default: true).
* `info_user`: String, giving useful information for race entrants, e.g. "Start at 10:00 PST". Can be edited by race monitors.
* `info_bot`: String, giving useful information for race entrants, e.g. a seed URL. Can only be edited by bots.
* `require_even_teams`: Boolean, requires all teams to have the same number of entrants before the race can start. Only applicable if `team_race` is true (default: false).
* `start_delay`: Integer (10-60), number of seconds the countdown should run for (default: 15).
* `time_limit`: Integer (1-72), maximum number of *hours* the race is allowed to run for (default: 24).
* `time_limit_auto_complete`: Boolean, changes race behaviour if everyone forfiets (race is considered completed/recordable instead of cancelled) (default: false).
* `streaming_required`: Boolean, indicates if race entrants must have a live stream to race. If not supplied, the category's default streaming rules are applied. If the category does not allow streaming rules to be overridden, this field is ignored (default: true).
* `auto_start`: Boolean, if true then the race will start as soon as everyone is ready. If false, it must be force-started (default: true).
* `allow_comments`: Boolean, allows entrants to add a comment to their result when finished (default: true).
* `hide_comments`: Boolean, causes comments to be hidden until the race is finished. Only applicable if `allow_comments` is true (default: false).
* `allow_prerace_chat`: Boolean, allows users to chat before the race begins (doesn't affect race monitors or moderators) (default: true).
* `allow_midrace_chat`: Boolean, allows users to chat while the race is ongoing (doesn't affect race monitors or moderators) (default: true).
* `allow_non_entrant_chat`: Boolean, allow users who are not entered in the race to chat (doesn't affect race monitors or moderators) (default: true).
* `chat_message_delay`: Integer (0-90), number of seconds to hold a message for before displaying it (doesn't affect race monitors or moderators) (default: 0).

Responses:
* **201 Created**: If form is valid and race room is succesfully opened, a 201 is returned. The `Location` header will provide the URL of the opened race room.
* **422 Unprocessable Entity**: If form is invalid, a 422 is returned. The content body (JSON) will contain an array of errors indicating what the problem(s) were.

### Edit a race

**URL: `https://racetime.gg/o/<category>/<race>/edit`**

Form data is the same as the start race endpoint, except:

* `invitational` may **not** be changed (use the `make_open` or `make_invitational` action instead).
* If the race has already started, the following fields may **not** be changed:
  * `goal`
  * `custom_goal`
  * `ranked`
  * `start_delay`
  * `time_limit`
  * `streaming_required`
  * `auto_start`

Races may not be edited after they are finished, or cancelled.


Responses:
* **200 OK**: If form is valid, a 200 is returned with an empty body.
* **422 Unprocessable Entity**: If form is invalid, a 422 is returned. The content body (JSON) will contain an array of errors indicating what the problem(s) were.

## Action buttons

![](botaction.png)

When sending chat messages, you can include up to four action buttons for users to click on, giving a quick and easy shortcut for your bot's most important features. Actions can do one of three things:

* Send a chat message immediately
* Show a survey modal allowing the user to select options
* Open a URL (in a new tab)

The Python `racetime-bot` library includes the `msg_actions` module, with classes to represent actions, surveys, and survey questions. It is recommended to use this when building bot actions, but if you're not using Python you can instead build actions using JSON blobs.

### Action syntax

Each action should be provided in the `message` data as an object. Here is a minimal example of two actions, one that sends a chat message when clicked, and one that opens a URL:

```json
{
  "action": "message",
  "data": {
    "message": "Your message goes here",
    "pinned": false,
    "actions": {
        "Roll a seed": {
            "message": "!roll default",
        },
        "Help": {
            "url": "https://www.google.com?q=How+do+I+rando"
        }
    },
    "guid": "<random string>"
  }
}
```

Additional fields can be added to actions to customise them further. See below for more details.

### Action data

Each action is an object containing the following fields:

* `message` (str): required if `url` is not present. This is the message that will be automatically sent by the user when the button is clicked.
* `url` (str): required if `message` is not present. URL that the button will link to.
* `help` (str): optional. Appears as title text when hovering over the button.
* `survey` (array): optional. A set of questions to pose to the user before submitting the message. Does not work with `url` actions.
* `submit` (str): optional. Sets the text for the submit button on the survey modal. Has no effect if there is no survey.

### Using surveys

![](botsurvey.png)

To build a survey, you need to supply an array of one or more questions for the user to answer. These will be rendered as a modal form. Once the user submits this form, the `message` will be sent. You can use the survey answers within the message using string interpolation.

Each question in a survey is an object containing the following fields:

* `name` (str): required. Identifies the value when sending a message.
* `label` (str): required. Friendly name for the question that appears to the user.
* `default` (str): optional. If set, provides a default value.
* `help` (str): optional. Extra text that appears below the input field.
* `type` (str): required. One of `'input'`, `'bool'`, `'radio'` or `'select'`.
* `placeholder` (str): optional. Only applies to `input` type - sets the placeholder text in the field.
* `options` (object): required if type is `radio` or `select`. A set of options the user can choose from, e.g. `{"off": "Off", "part": "Partial"}`.

Putting it all together, here is an example message with an action button and a survey:

```json
{
  "action": "message",
  "data": {
    "message": "Welcome! Use the button below to get your seed. 🐦",
    "pinned": true,
    "actions": {
        "Get a tasty seed": {
            "message": "!roll ${preset} ranked=${ranked} enemizer=${enemizer}",
            "submit": "Give me seeds!",
            "survey": [
                {
                    "name": "preset",
                    "label": "Preset",
                    "type": "select",
                    "options": {"standard": "Standard", "toasty": "Extra Toasty", "easy": "Easy mode"}
                }, {
                    "name": "ranked",
                    "label": "Ranked mode",
                    "type": "bool",
                    "help": "Enabling ranked mode will draw this seed from the current ladder tournament league division"
                }, {
                    "name": "enemizer"
                    "label": "Enemizer",
                    "type": "radio",
                    "options": {"off": "Off", "partial": "Partial", "full": "Full"},
                    "default": "off"
                }
            ]
        }
    },
    "guid": "<random string>"
  }
}
```