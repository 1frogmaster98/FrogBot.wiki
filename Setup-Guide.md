# Setup Guide

### • At First

When you first invite the bot, you should run the following commands to set up the server exactly how you want it. 

> The default the settings are:

> `prefix:` "."

> `modLogChannel`: "mod-log"

> `msgLogChannel`: "msg-log"

> `modRole`: "Moderator"

> `adminRole`: "Administrator"

> `welcomeChannel`: "welcome"

> `welcomeMessage`: "Say hello to $user$, everyone!"

> `welcomeType`: "message"

> `rankupMessage`: "$mention$, You've leveled up to level $level$! Ain't that dandy?"

> `rankupChannel`: "reply"

> `serverLogChannel`: "server-log"

> `goodbyeChannel`: "bye"

> `goodbyeMessage`: "Goodbye $user$!"

> `discordLinks`: "false"

> `discordLinkMessage`: "$mention$, you aren't allowed to post invite links!"

Capitalization MATTERS, let me repeat, CAPITALIZATION MATTERS. Do not mention any roles! This is so that you can have two roles with mod and Mod, enabling advanced settings. It's just more customization for guild owners.

To set any of these so that your channels start working, use the `set` command.

> Example: `set adminRole admin` - This will set your admin role to be exactly admin. DO NOT @MENTION the role. It will search your roles for it.

### • How to Set the Prefix

`set prefix [new prefix]` - You can have a complicated prefix with capitals or just a symbol. Your choice.

### • How to Setup Logs

`set modLogChannel [mention channel]` - Tracks moderation actions, creates a case, and allows editing.

`set msgLogChannel [mention channel]` - Tracks individually deleted messages, attempts to pull from the audit log to include who delete whose message. Also tracks mass deletions with `clean`.

`set serverLogChannel [mention channel]` - Tracks changes to your Discord Guild, as well as log guild member updates, leaving members, message edits, bulk deletions (only if using .clean), role creations, edits, deletions, and much much more!

### • How to Setup the Mod and Admin Roles

`set adminRole [mention role]`  - Check the [command reference](https://github.com/1frogmaster98/FrogBot/wiki/Command-Reference) for what commands require what roles. You can also just give your admin certain permissions to override this entirely.

`set modRole [mention role]`  - Check the [command reference](https://github.com/1frogmaster98/FrogBot/wiki/Command-Reference) for what commands require what roles. You can also just give your moderator certain permissions to override this entirely.

### • How to Setup a Welcome Message

`set welcomeChannel [mention channel]` - Sets the welcome message to this channel.

`setjoin [message]` - You can include new lines, spaces, formatting, and everything else.

`joinembed` - Walks you through the Embed Generator to set your welcome message!

**Tags you can use in your welcome message include:**

`$mention$` - Mentions the user.

`$user$` - Prints the user's name.

`$count$` - Total member count.

`$id$` - Prints the ID of the user.

`$guild$` - Prints the guild name.

### • How to Setup a Goodbye Message

`set goodbyeChannel [mention channel]` - Sets the goodbye message to this channel.

`set goodbyeMessage [message]` - You can include new lines, spaces, formatting, and everything else.

**Tags you can use in your goodbye message include:**

`$mention$` - Mentions the user.

`$user$` - Prints the user's name.

`$count$` - Total member count.

`$id$` - Prints the ID of the user.

`$guild$` - Prints the guild name.

### • How to Make New Members Agree to Your Rules

`.set rules` - Walks you through the process of setting up this feature.

You will set what channel to watch, what role to give, and what message to watch for. This gives you full customization over this feature!

### • How to Disable or Set a Rankup Channel

`set rankupChannel [mention channel]` - Sends all level up messages to this channel. Use none for no message, or reply to have it automatically reply to the message that caused the rankup.

`set rankupMessage [message]` - Set a personal message for rankup!

**Tags you can use in your rankup message include:**

`mention$` - Mentions the user.

`$user$` - Prints the user's name.

`$count$` - Total member count.

`$id$` - Prints the ID of the user.

`$guild$` - Prints the guild name.

`$level$` - Prints the level achieved.

### • How to Block Discord Invite Links

`set discordLinks [true/false]` - Sets the bot to actively delete and log them or not.

`set discordLinkMessage [message]` - Sets the invite link message. Try none to have the bot not respond at all, rather just delete the message.

By default the bot will not remove links, set to true to have the bot remove them. This will ignore all members with your set `modRole` or `adminRole` as well as anyone who has the Administrator permission.

**Tags you can use in your block message include:**

`$mention$` - Mentions the user.

`$user$` - Prints the user's name.

`$count$` - Total member count.

`$id$` - Prints the ID of the user.

`$guild$` - Prints the guild name.

### • How to Block Newly Created Discord Accounts

This is off by default, if you want to enable it, simply run the command and follow the prompts! It will log it to your mod-log if you have it enabled.

`set newuser` - Turn off and on this feature.

### • Custom Commands

The only custom command by default is `ayy`. Feel free to remove or add new ones!

`custom` - The only command you need to know, it'll walk you through the process of setup.

There are a ton of tags that you can use! Here is the list, feel free to use these anywhere!

`$user$` - Prints the username of the person who used the command.

`$count$` - Prints the member count of the server.

`$mention$` - Mentions the user who sent the message.

`$id$` - Prints the ID of the user who sent the message.

`$guild$` - Prints the guild name.

`$args$` - Prints all the arguments after the command.

`$arg0$` - Prints only the FIRST argument after the command.

`$arg1$` - Prints only the SECOND argument after the command.

`$arg2$` - Prints only the THIRD argument after the command.

`$arg3$` - Prints only the FOURTH argument after the command.

`$arg4$` - Prints only the FIFTH argument after the command.

`$delete$` - Deletes the command that was sent so that it's only the bot's response.

Looking for more tags that you can use? Ask away in the [Discord](https://frogmaster.xyz/FrogBot_Support)!