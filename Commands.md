# Azure Commands
Every command is listed with the required bot permissions (e.g. `[B:BAN_MEMBERS]`) and the required user permissions (e.g. `[U:MANAGE_MESSAGES&MANAGE_ROLES]`), as well as its usage.

Here's a list of other things you may need to know before going to the commands:
- The wiki uses the default prefix `//`. Use the prefix you assigned if you have assigned a custom prefix.
- Parameters enclosed in `<>` are required, parameters in `[]` are optional
- Different types of parameters you can use are seperated by `|` (e.g. `//prefix <"reset"|New Prefix>`)
- Parameters enclosed by `""` are to be taken literal (in the above example, `"reset"` is to actually be typed to reset the prefix, `New Prefix` is the new prefix for the bot)
- The use of `{}` before a parameter means that this parameter should only be used together with the parameter in the curly braces (e.g. `//channel <"add"|"remove"> <#channel-mention|channel-name|Channel ID> <{1:"add"}Category Name>`)
- `@Mention` means to mention the wanted user
- `Username` means just the username (recommended to be used with discriminator, in case that there are multiple users with that name)
- `* ID` use the objects ID (you can get most ID's by enabling Developer Mode in the settings, right clicking on the object and then clicking on `Copy ID`)
- `#channel-name` is the "channel mention"

## Kick
[B:KICK_MEMBERS] [U:KICK_MEMBERS]

**Usage:** `//kick <@Mention|Username|User ID> [Reason]`  
**Example:** `//kick @Wumpus Got toxic over a game of CS:GO`  
**Explanation:** Kicks the specified user. A reason for the kick can be added. The caller needs to be hierarchically higher than the specified user.

## Ban
[B:BAN_MEMBERS] [U:BAN_MEMBERS]

**Usage:** `//ban <@Mention|Username|User ID> [Reason]`  
**Example:** `//ban @Mallory Abuse of mod powers by pinging everyone to often`  
**Explanation:** Bans the specified user. A reason for the ban can be added. The caller needs to be hierarchically higher than the specified user.