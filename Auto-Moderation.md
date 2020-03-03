# Auto Moderation

### • Block Discord Invite Links

`set discordLinks [true/false]` - Sets the bot to actively delete and log them or not.

`set discordLinkMessage [message]` - Sets the invite link message. Try none to have the bot not respond at all, rather just delete the message.

By default the bot will not remove links, set to true to have the bot remove them. This will ignore all members with your set `modRole` or `adminRole` as well as anyone who has the Administrator permission.

**Tags you can use in your block message include:**

`$mention$` - Mentions the user.

`$user$` - Prints the user's name.

`$count$` - Total member count.

`$id$` - Prints the ID of the user.

`$guild$` - Prints the guild name.

### • Block Newly Created Discord Accounts

This is off by default, if you want to enable it, simply run the command and follow the prompts! It will log it to your mod-log if you have it enabled.

`set newuser` - Turn off and on this feature.

### • Rename Usernames that have Cuss Words

This is off by default. This simply checks the users in your discord whenever there is a message, and it renames anyone with cuss words. If you are getting a lot of false positives feel free to join the Discord, or message the bot directly to open a ticket!

`set rename` - Toggles this feature.

### • Block Cuss Words

This is off by default. This will block any cuss words that a user may send and log it.

`set blacklist` - Toggles this feature.
