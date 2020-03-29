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

To set any of these so that your channels start working, use the `set` command.

> Example: `set admin`

### • How to Set the Prefix

`set prefix` - You can have a complicated prefix with capitals or just a symbol. Your choice.

### • How to Setup Logs

`set logs` - Walks you through the process.

### • How to Setup the Mod and Admin Roles

`set admin` - Walks you through the process.

`set mod` - Walks you through the process.

### • How to Setup a Welcome Message

`set welcome` - Walks you through the process.

**Tags you can use in your welcome message include:**

`$mention$` - Mentions the user.

`$user$` - Prints the user's name.

`$count$` - Total member count.

`$id$` - Prints the ID of the user.

`$guild$` - Prints the guild name.

### • How to Setup a Goodbye Message

`set goodbye` - Walks you through the process.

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

`set rankup` - Walks you through the process.

**Tags you can use in your rankup message include:**

`mention$` - Mentions the user.

`$user$` - Prints the user's name.

`$count$` - Total member count.

`$id$` - Prints the ID of the user.

`$guild$` - Prints the guild name.

`$level$` - Prints the level achieved.

### • How to create Custom Commands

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

`$addrole:ROLEID$` - Adds a role based off the ID.

`$removerole:ROLEID$` - Removes a role based off the ID.

Looking for more tags that you can use? Ask away in the [Discord](https://frogmaster.xyz/FrogBotSupport)!

### • How to Setup the Currency System

`set currency` will walk you through the process. You will need to choose what your currency name is, as well as where to post purchase receipts. Once those are finished, feel free to start adding things to the shop!