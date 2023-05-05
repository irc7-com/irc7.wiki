# Chat Server

## Commands

|Name   	|Implemented   	|Irc   	|Details   	|   	|
|---	|---	|---	|---	|---	|
|Admin   	|X   	|   	|IRC   	|Not customizable   	|
|Info   	|X   	|   	|IRC   	|   	|
|Invite   	|   	|   	|   	|   	|
|Ison   	|X   	|   	|IRC   	|   	|
|Join   	|X   	|   	|IRC   	|   	|
|Kick   	|X   	|   	|IRC   	|   	|
|Links   	|X   	|   	|IRC   	|   	|
|List   	|X   	|   	|IRC   	|   	|
|Mode   	|X   	|   	|IRC   	|Some modes not available (See modes)   	|
|Names   	|X   	|   	|IRC~IRC8   	|   	|
|Nick   	|-   	|   	|IRC   	|Cannot change nickname after register   	|
|Notice   	|X   	|   	|IRC   	|   	|
|Part   	|X   	|   	|IRC   	|   	|
|Pass   	|X   	|   	|IRC   	|No credentials store   	|
|Ping   	|X   	|   	|IRC   	|   	|
|Pong   	|X   	|   	|IRC   	|   	|
|Privmsg   	|X   	|   	|IRC   	|   	|
|Quit   	|X   	|   	|IRC   	|   	|
|Time   	|X   	|   	|IRC   	|   	|
|Topic   	|X   	|   	|IRC   	|   	|
|Trace   	|X   	|   	|IRC   	|Unsupported   	|
|User   	|X   	|   	|IRC   	|Needs verification   	|
|Userhost   	|X   	|   	|IRC   	|   	|
|Users   	|X   	|   	|IRC   	|Unsupported/Disabled   	|
|Version   	|X   	|   	|IRC   	|   	|
|Who   	|   	|   	|   	|   	|
|Whois   	|X   	|   	|IRC   	|Missing some raws   	|
|Whowas   	|X   	|   	|IRC   	|Unsupported   	|
|Access   	|   	|   	|   	|   	|
|Auth   	|X   	|   	|IRC~IRC8   	|GateKeeper V4, NTLM (Does not work on Windows11 Arm?)   	|
|Away   	|   	|   	|   	|   	|
|Create   	|   	|   	|   	|   	|
|Data   	|   	|   	|   	|   	|
|Event   	|   	|   	|   	|   	|
|Ircx   	|X   	|   	|   	|   	|
|Isircx   	|   	|   	|   	|   	|
|Kill   	|   	|   	|   	|   	|
|Listx   	|   	|   	|   	|   	|
|Prop   	|X   	|   	|IRCX   	|Some properties are not implemented, or functional (See props)   	|
|Reply   	|   	|   	|   	|   	|
|Request   	|   	|   	|   	|   	|
|Whisper   	|X   	|   	|IRCX   	|Some raws are unavailable   	|
|Ircvers   	|X   	|   	|IRC3   	|   	|
|Operwall   	|   	|   	|   	|   	|
|Redirect  	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|

## Channel Modes

|Name   	|Implemented   	|Irc   	|Details   	|   	|
|---	|---	|---	|---	|---	|
|BanList   	|   	|   	|IRC   	|   	|
|InviteOnly   	|   	|   	|IRC   	|   	|
|Key   	|   	|   	|IRC   	|   	|
|Moderated   	|X   	|   	|IRC   	|   	|
|NoExtern   	|X   	|   	|IRC   	|   	|
|Private   	|   	|   	|IRC   	|   	|
|Secret   	|   	|   	|IRC   	|   	|
|TopicOp   	|   	|   	|IRC   	|   	|
|UserLimit   	|   	|   	|IRC   	|   	|
|Operator   	|X   	|   	|IRC   	|   	|
|Voice   	|X   	|   	|IRC   	|   	|
|Owner   	|X   	|   	|IRCX   	|   	|
|Auditorium   	|   	|   	|IRCX   	|   	|
|AuthOnly   	|   	|   	|IRCX   	|   	|
|Clone   	|   	|   	|IRCX   	|   	|
|Cloneable   	|   	|   	|IRCX   	|   	|
|Hidden   	|   	|   	|IRCX   	|   	|
|Knock   	|   	|   	|IRCX   	|   	|
|NoFormat   	|   	|   	|IRCX   	|   	|
|NoWhisper   	|   	|   	|IRCX   	|   	|
|Registered   	|   	|   	|IRCX   	|   	|
|Service   	|   	|   	|IRCX   	|   	|
|   	|   	|   	|   	|   	|


## User Modes

|Name   	|Implemented   	|Irc   	|Details   	|   	|
|---	|---	|---	|---	|---	|
|Invisible   	|   	|   	|IRC   	|   	|
|Oper   	|   	|   	|IRC   	|   	|
|ServerNotice   	|   	|   	|IRC   	|   	|
|WallOps   	|   	|   	|IRC   	|   	|
|Admin   	|   	|   	|IRCX   	|   	|
|Gag   	|   	|   	|IRCX   	|   	|
|Isircx   	|X   	|   	|IRCX   	|   	|
|Host   	|X   	|   	|IRC3   	|   	|

## Channel Props

|Name   	|Implemented   	|Irc   	|Details   	|   	|
|---	|---	|---	|---	|---	|
|ACCOUNT   	|   	|IRCX   	|   	|   	|
|CLIENT   	|   	|IRCX   	|   	|   	|
|CLIENTGUID   	|   	|IRCX   	|   	|   	|
|CREATION   	|   	|IRCX   	|   	|   	|
|HOSTKEY   	|   	|IRCX   	|   	|   	|
|LAG   	|   	|   	|IRCX   	|   	|
|LANGUAGE   	|   	|IRCX   	|   	|   	|
|MEMBERKEY   	|   	|IRCX   	|   	|   	|
|NAME   	|   	|IRCX   	|   	|   	|
|OID   	|   	|   	|IRCX   	|   	|
|ONJOIN   	|   	|IRCX   	|   	|   	|
|ONPART   	|   	|IRCX   	|   	|   	|
|OWNERKEY   	|X   	|IRCX   	|   	|   	|
|PICS   	|   	|IRCX   	|   	|   	|
|SERVICEPATH   	|   	|IRCX   	|   	|   	|
|SUBJECT   	|   	|IRCX   	|   	|   	|
|TOPIC   	|X   	|IRCX   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|

## User Props

|Name   	|Implemented   	|Irc   	|Details   	|   	|
|---	|---	|---	|---	|---	|
|OID   	|   	|   	|IRCX   	|   	|
|NAME   	|   	|IRCX   	|   	|   	|
|MSNPROFILE   	|   	|IRC3   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|


## Server Access

|Name   	|Implemented   	|Irc   	|Details   	|   	|
|---	|---	|---	|---	|---	|
|DENY   	|   	|   	|   	|   	|


## Channel Access

|Name   	|Implemented   	|Irc   	|Details   	|   	|
|---	|---	|---	|---	|---	|
|GRANT   	|   	|   	|   	|   	|
|DENY   	|   	|   	|   	|   	|
|OWNER   	|   	|   	|   	|   	|
|HOST   	|   	|   	|   	|   	|
|VOICE   	|   	|   	|   	|   	|


## User Access

|Name   	|Implemented   	|Irc   	|Details   	|   	|
|---	|---	|---	|---	|---	|
|GRANT   	|   	|   	|   	|   	|
|DENY   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|


# Directory Server

## Commands

|Name   	|Implemented   	|Irc   	|Details   	|   	|
|---	|---	|---	|---	|---	|
|Create   	|   	|   	|   	|   	|
|Finds   	|X   	|   	|   	|Not connected to CS   	|
|Ircvers   	|X   	|   	|   	|   	|
|Listz   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
|   	|   	|   	|   	|   	|
