# Command Reference

`[]` is required `<>` is optional

## • Default

### ○ Usable by Anyone

`.help <command>` - Sends a list of commands to your PMs, or sends information specific about a command!

`.drop` - A drop rate calculator for any game that provides the percent! Aliases - droprate, chance, drops

`.join` - Sends the invite link.

`.leaderboard` - Shows the top 10 users in the rankings! Aliases - lb

`.members` - Shows a count of online out of offline members in your guild!

`.ping` - Tests the bots latency to Discord.

`.prefix` - Shows the prefix.

`.premium` - Tests to see if your guild has Premium activated or not!

`.rank` - Shows your rank and total xp!

`.userinfo [Mention or ID]` - Shows information about a user!

`.guildinfo <id>` - Shows information about a guild the bot is in!

## • Fun

### ○ Usable by Anyone

`.avatar <@users>` - Shows the avatar of yourself or multiple others!

`.goodjob <@users>` - Sends good job to @users! Aliases - gj

`.hype` - Sends hype!

`.laugh` - Elon Musk Laugh (my favorite)!

`.noticeme` - You will be noticed!

`.pcmasterrace` - You know it!

`.superlaugh` - Elon Musk x3!

## • Gifs

### ○ Usable by Anyone

`.thumbsup` - Sends a line version of thumbs up!

`.coinflip` - Flips a coin.

`.cry` - Cries in Anime.

`.dance` - Dances in Anime.

`.insult <@mention>` - Insult someone... in Anime.

`.laugh` - Laugh... in Anime...

`.punch <@mention>` - Punches someone... getting the trick?

`.reverse` - REVERSE CARD!

`.slap <@mention>` - Slaps someone... ANIME STYLE!

`.suicide` - Kills yourself.

## • Music

### ○ Usable by Anyone

`play [name or url]` - Plays a music track by either searching for it, or following a link.

`pause` - Pauses the music.

`resume` - Resumes the music.

`search [name or url]` - Returns results and allows you to pick one.

`skip` - Skips the current track.

`queue` - Shows what is currently queue'd up.

`remove [song]` - Removes a song from the queue.

`volume [1-200]` - Sets the volume.

`clear` - Clears the playlist.

`leave` - Leaves the voice channel. CURRENTLY A TINY BIT BUGGY LOL.

`loop` - Loops either a single song, or an entire playlist.

`nowplaying` - Shows what is currently playing, try `np`.

## • Mod

### ○ Commands Requiring the "Moderator" Role in your Guild or Certain Permissions

`.ban [ID or @mention] <reason>` - Bans a user by ID or mention with reason! REQUIRED PERMISSIONS - `BAN_MEMBERS`

`.clean [# of message <= 100]` - Cleans up to 100 messages! Aliases - clear REQUIRED PERMISSIONS - `MANAGE_MESSAGES`

`.config` - Sends the guild settings, see SETUP. REQUIRED PERMISSIONS - `MANAGE_ROLES`

`.hide [#channel]` - Hides a channel from a specified role.

`.kick [ID or @mention] <reason>` - Kicks a user by ID or mention with reason! REQUIRED PERMISSIONS - `KICK_MEMBERS`

`.lock` - Locks a channel by changing the @everyone permissions to not be able to send! REQUIRED PERMISSIONS - `MANAGE_CHANNELS`

`.mute [@mention]` - Mutes a mentioned user by adding the newly created muted role. REQUIRED PERMISSIONS - `MANAGE_ROLES`

`.reason [case number] [new reason]` - Adjust your case logs after you performed an action!

`.show [#channel]` - Shows a channel to a specified role.

`.space` - Adds a huge space to help clear chat. Very useful if you are unable to clear due to 2 week limit! Aliases - spacer REQUIRED PERMISSIONS - `MANAGE_MESSAGES`

`.tempmute [@mention] [time in minutes]` - Mutes a member for X amount of time in minutes! REQUIRED PERMISSIONS - `MANAGE_ROLES`

`.unlock` - Unlocks a channel by setting @everyone's permission to send messages! REQUIRED PERMISSIONS - `MANAGE_CHANNELS`

`.unmute [@mention]` - Unmutes a user! REQUIRED PERMISSIONS - `MANAGE_ROLES`

## • Admin

### ○ Commands Requiring the "Admin" Role in your Guild or Certain Permissions

`.embed <edit>` - Starts up the embed generator! REQUIRED PERMISSIONS - `ADMINISTRATOR`

`.givepoints [@mention] [amount]` - Adds points to a user on the scoreboard. Try givepoints @mention -[points] to remove points or correct a mistake. REQUIRED PERMISSIONS - `ADMINISTRATOR`

`.set [setting] [parameter]` - Sets your specifc guild settings, see SETUP. REQUIRED PERMISSIONS - `ADMINISTRATOR`

`.setjoin [message]` - Sets the welcome message! REQUIRED PERMISSIONS - `ADMINISTRATOR`

`.joinembed` - Starts the embed generator for a welcome message! REQUIRED PERMISSIONS - `ADMINISTRATOR`

`.say [text]` - The bot responds with whatever you just said, you talk through the bot! REQUIRED PERMISSIONS - `ADMINISTRATOR`

## • Owner

### ○ Commands for Only Myself, You Can View Them Though ;)

`.eval` - Google it.

`.guilds` - Lists the guilds the bot is in.

`.load` - Loads a new command.

`.reload` - Reloads an edited command.

`.reset` - Resets the status.

`.restart` - Restarts the bot.

`.status [status]` - Sets the status.

`.test` - A placeholder command.

`.totalguilds` - Sends how many guilds the bot is in.

`.unload` - Unloads a command. if only it worked! Lol

`.whitelist` - Lists the whitelisted servers.