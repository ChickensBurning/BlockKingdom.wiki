# Commands
## User Commands
**`/cpublic`** - _Creates a public protection_<br />
Alias of: `/lwc -create public` or `/lwc -c public`<br />
Anyone can use a Public protection, but no one can protect it.<br />

**`/cprivate`** - _Create a private protection_<br />
Alias of: `/lwc -create private` or `/lwc -c private`<br />
Private means private: you can also allow other users or groups to access the block as well. This is done by adding them after "private". You can add more than one group and/or user per command.<br />
When you prefix a User or Group with an '@', this User/Group will be able to modify the block and add other users. They cannot disable the owner from modifying it.<br />

Example:<br />
`/lwc -c private Username g:Groupname @username2`<br />
`/cprivate Username g:Groupname @username2`<br /><br />

**`/cpassword`** - _Password-protect a block_<br />
Alias of: `/lwc -create password` or `/lwc -c password`<br />
Each time you login you need to enter the password to access it (if someone else knows the password, they can access it too).<br />

**`/cmodify`** - _Modify an existing protection, adding or removing users and/or groups._<br />
Alias of `/lwc -modify` or `/lwc -m`<br />
See `/lwc create`, the example for private protections. The same syntax is used for this command.<br />
There's an additional prefix however. Writing a '-' infront of a User or Group removes the access from the block.<br />

Example:<br />
`/lwc -m -g:Members` - removes access to the chest for all Members<br />
`/cmodify -User1 @someguy` - removes access to the block for User1 and gives SomeGuy advanced privileges<br />
`/cmodify town:SomeTown` - grants access to the block for all members of SomeTown (Note: Tested with Towny)
<br /><br />

**`/cunlock`** - _Unlock a password-protected block_<br />
Alias of: `/lwc -unlock` or `/lwc -u`<br />

**`/cinfo`** - _Punch a protection to view information on it_<br />
Alias of `/lwc -info` or `/lwc -i`<br />

**`/cremove`** - _Removes protection from a block_<br />
Alias of `/lwc -remove` or `/lwc -r`<br />

**`/climits`** - _View the amount of protections you are allowed to own_<br />
Alias of `/lwc -info limits` or `/lwc -i limits`<br /><br />


**`/lwc mode <mode name> <on/off>`**<br />

**Persistent mode** will let you perform your last command on multiple blocks, untill you turn it off.<br />
**`/lwc mode persist <on/off>`** - _Turns on/off the persist mode_<br />

**Droptransfer mode** makes dropped items automatically go to a designated chest<br />
**`/lwc mode droptransfer select`** - _Select the chest drops go to_<br />
**`/lwc mode droptransfer <on/off>`** - _Enable/disable the droptransfer_<br />
**`/lwc mode droptransfer status`** - _Display the status of the droptransfer_<br />
<br />

**`/lwc flag <flag name> <on/off>`**<br />
Usable flags: _magnet_, _redstone_, _autoclose_, _allowexplosions_, _hopper_, _exemption_<br />

**Redstone:** If "on", redstone can influence the protected block, e.g. open doors, disable hopper.<br />
Alias: `/credstone <on/off>`<br />
**Magnet:** Put nearby dropped items into the protected chest (or other blocks with inventories)<br />
**AutoClose:** Automagically close a protected door if it was opened<br />
**AllowExplosions:** Allows the protected block to be destroyed by an explosion<br />
**Hopper:** Controls whether or not hoppers can be used on a protected block<br />
**Exemption:** _(Admin-only)_ Protection is exempt from being auto removed from LWC<br />
<br />
Example:<br />
`/lwc flag hopper off`<br />
`/lwc flag magnet on`<br />
For more information read [Protection Flags](../Protection-Flags)<br />

**`/lwc menu`**<br />
The basic version of the menu displays basic commands like `/cprivate` and `/cinfo`. The advanced version lets you see more info and detailed commands.<br />