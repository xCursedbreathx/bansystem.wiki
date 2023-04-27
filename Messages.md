```

[Messages]

onlyplayercommand = "&cYou can only use this command as a player!"
onlyconsolecommand = "&cYou can only use this command from the console!"
notenounghpermissions = "&cYou don't have enough permissions to use this command!"

idnotfound = "&cThe ID you entered was not found!"
playernotfound = "&c%player% could not be found!"

banbypass = "&cYou can´t ban %player% because he has the Permissions: bansystem.bypass"
bannotify = "&7%player% has been banned by %by% for %reason% until %time% with type: %type%"
unbannotify = "&7%player% was unbanned by %by% type: %type%"

bannedscreen = "&cYou are banned from this Server!\n\n&7Reason: &c%reason% \n&7Banned by: &c%by% \n&7Banned until: &c%time%"

```

Currently you can only edit this messages planing on changing this in later version.

Current Placeholders are:

%player% is replaced with the Target Playername.
%by% is replaced with the Playername who used the Command.
%reason% is replaced with the Reason for the Ban.
%type% is replaced with global/server changing with what type the player get banned. ( Global - Networkban, Server - Single/Multiple Server Ban )
%time% is replaced with the time until what date/time the Player is unbanned. ( Replaced with "PERMANENT" when time is "0" )

Please use the placeholders only in the named Messages:

%player% - playernotfound, bannotify, unbannotify
%by% - bannedscreen, bannotify, unbannotify
%reason% - bannedscreen, bannotify
%type% - bannofity, unbannotify
%time% - bannotify, bannedscreen