## This list is very outdated! (A lot of stuff didn't get reimplemented yet)

|Command|Parameters|Function|Permission|
|-------|-----------------|--------|----------|
|Move|user,position| Moves specified user to position| Bouncer+|
|Ping|none|Bot responds with Pong! to indicate if bot can see their chat|Regular+|
|ui| user | grabs user's data that bot has seen since they first joined room. | Manager+|
|about| none | sends chat of who created/ modified the bot| Regular+|
|checkglobals|  update or purge or none | If update, updates bot's stored data with current session. If purge clears all data of users with less than 5 woots stored. If none sends chat of how many users bot has seen , first time launched, and size of file| Manager+|
|purge| none | resets current session data | Manager+|
|cdelete| user or all or gray | If user either deletes or disables deleting of that user's chat. If all deletes ALL chat. If gray deletes all gray chat | Manager+|
|toggle| debug or history or urban or welcome or forceskip |  If debug disables command listener and logs data instead. WARNING: DO NOT USE (permission must be co host and above to use). If history enables or disables the history skip. If urban enables or disables the Urban Dictionary search. If welcome enables or disables the user join / leave messages. If forceskip enables or disables the forceskipping of songs when they end. NOTE extremely buggy and might skip middle of song.| Manager+|
|reload| none or nosave or commands | If none reloads the bot file. If nosave refreshes the browser bot is running on. If Commands reloads the commands file. | Manager+|
|die| none | Disables the bot and renders all functions useless. | CoHost+ |
|staff| none | Mentions all staff in room regardless of afk | Regular+ |
|activestaff| none | Mentions all staff in room that are not afk ( have talked in the previous 20 minutes) | Regular+ |
|voteratio| user | Sends chat of user's woot/meh ratio and how many times they've wooted / mehed | Bouncer+ |
|afks| none | Sends chat of all afk dj's in waitlist (have not talked in the previous 20 minutes) | Bouncer+|
|allafks| none | Sends chat of all afk dj's in room | Bouncer+ |
|cancel| none | Cancels the 7 minute time skip for current song | Bouncer+ |
|kick| user, time,  | If no time specified bans user for an hour. If time is 1 or 60 will ban for hour. If time is -1 permanent ban. If time is 24 or 1440 bans for one day. | Bouncer+ | 
|fb| none | Sends chat of current facebook group | Regular+ |
|rules| none | Sends chat of room rules | Regular+|
|dclookup | none or user| if none and is staff will readd to previous waitlist position. If user will send chat of when last disconnected and readd to previous waitlist position | Bouncer+
|stats| none | Sends chat of when bot first launched, total votes it has seen, avg woots per song. | Bouncer+|
|status| none | Sends chat of when bot first launched, and all relevant info about which features are enabled / disabled | Bouncer+|
|sync| none | Synchronizes the stored vote data of bot with current session. | Manager+ |
|reward| user | Rewards a user with a randomly selected reward | Regular+ |
|bonus| none | Gives a user a bonus for playing a good song | Regular+ |
|punish| user | Punishes a user with a randomly selected punishment | RDJ+ |
 
###Note 1 All commands will start with ! ###
###Note 2 unless otherwise specified any user delegated by Debs and thedark1337 on plug has access to all commands regardless of rank.###
###Note 3  All commands have a timeout of 20 seconds unless co host or above or as delegated by Debs and thedark1337.###
###Note 4 All commands that don't have parameters CAN be chained together. ex: !about !fb !afks would all send together in one message.###


##Example with parameters##

If you want to chain non parameter commands with parameter ones do !command  !command parameter
ex: !stats !toggle history

If it is user it would be !command @user or !command user  ie: !voteratio @thedark1337 or !voteratio thedark1337.

If it is other parameters it'd be !command parameter. ie: !toggle history or !toggle urban. 

If it is kick it would be !kick @user time reason: reason.  (reason being the reason why kicked and time being for how many minutes kicked.) Note unless it doesn't say or you can't chain the parameters. 