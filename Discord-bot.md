You can add our [Discord bot](https://github.com/racetimeGG/racetime-discord-bot) to your server to announce new races when they're opened up, and allow users to see a list of ongoing races at any time. This process is pretty simple, and the following guide will take you through it.

### How it works

The bot will post a new message in your chosen text channel when a new race is opened. It looks something like this:

![](discord-announce.png)

You can set up the bot to announce races from any category on the site. Additionally, the bot will post up a list of current/ongoing races in those categories whenever a user uses the `!races` command.

### Initial setup: Adding bot to your server

To add our bot, click on the following link:

**[Connect racetime.gg bot to Discord](https://discord.com/api/oauth2/authorize?client_id=670001312510902305&permissions=19456&scope=bot)**

You must be a Discord server administrator to add new bots.

### Configuring race announcers

The following commands allow server administrators to set up the bot's behaviour on their server. Users who do not have the Administrator permission cannot use these commands to configure the bot.

#### Add new announcer

To add a new race announcer, you will need to know the slug of the category (or categories) you wish the bot to announce races for.

To determine this, first find the category page on the site. Then simply take the last part of the URL to get the slug, so for example the [Ocarina of Time Randomizer](https://racetime.gg/ootr) category slug is **ootr**, the last part of the URL: https\://racetime.gg/**ootr**.

Once you know the slug, add an announcer using the `/rtadd` slash command:

```
/rtadd channel:general category:ootr
```

Make sure you specify a channel that the bot has permission to view. You can add multiple categories to the same channel, if you like.

#### List current announcers

You can view a list of current race announcers using the `/rtlist` slash command. This will show you all categories being announced in each channel.

#### Clear existing announcers

To clear existing race announcers out of a channel use the `/rtclear` command:

```
/rtclear channel:general
```

This will remove all race announcers previously added to this channel.
