![](http://towny.palmergames.com/wp-content/uploads/2013/01/townylogo.png)
# The Hierarchy
## Nomads
Nomads are simply players who are not part of any town. They are landless and their permission nodes are configurable via TownyPerms.yml. Nomads can purchase Embassy plots if they have been given towny.command.plot.claim in the Townyperms.yml
Residents

Every person who joins your server can become a resident (by default they are given the towny.town.resident permission node in townyperms.yml’s nomad section.) Residents have their own command /resident which used by itself outputs a Resident Screen, displaying Money, Town, Plots owned and Friends.

Residents can join towns or choose to start a town of their own. Residents can also be put into one town automatically when they join the server for the first time by setting default_town_name: '' in the config.yml.

Residents who join towns can claim plots that the Mayor of the town has set for sale. When a resident owns 1 or more plots, they will see a new line on their Resident Screen, showing plots owned and a perm line showing the plot perms given on all plots that resident owns.

## Towns
A town is a collection of residents (or just one resident) with one resident as the mayor. A town also has a bank which the mayor can withdraw from. A mayor can also have assistants who have the same powers as him/herself. Towns can have taxes that will be taken at the end of each day interval.

Towns usually grow outwards from their home block, the townblock the mayor stood in during town creation. Townblocks need to be claimed beside other townblocks, unless the mayor claims an outpost in the wilderness.

Towns can be limited to a number of residents using the config option global_town_settings.max_residents_per_town, by default this is not limited.

All of the towns on a server can be seen in a list using /town list.
Mayors

Mayors run towns and with the help of their assistants, manage a town and its residents. Mayors have their permission nodes configurable via TownyPerms.yml.

Mayors can decide which ranks their residents fall into, in their town. This can be a Town Assistant or any other custom ranks created by the server admin in the townyperms.yml file. Mayors can see the available ranks using ‘/town ranklist’ command. Players are ranked using /town rank {add|remove} {playername} {rankname}. A player can have more than one rank assigned, allowing admins to create diverse town-roles such as bankers, builders, inviters for the mayor to choose for their trusted residents.

It is not possible to run two towns unless you are also an admin. An admin can do the following to manage two or more towns:

Example: Admin Bob
Admin Bob wants to have a server-town, and his own town. Bob would start by creating his Server Town and setting up taxes, plotprices, permissions. This sort of town should not give residents, allies or outsiders permissions in the Server Town.
Bob can give himself more townblocks using the /ta givebonus {townname} {#} command.
When Bob finished making his town the way he wants he uses /townyadmin set mayor {townname} npc to place a fake 'npc' resident as mayor of the Server Town.
Then Bob leaves Server Town and creates his own town. Using the /townyadmin set mayor {townname} npc command Bob can flip back and forth between towns.
Bob doesn't have to leave his town to add players to the Server Town though! He can use /townyadmin town {townname} add {playername}  to add players to the Server Town or set default_town_name: 'Server_Town' in config.yml.
Bob can also add the NPC town into a nation using /ta nation {nation} add {town}.

## Outlaws

As of Towny 0.92.0.0, towns (typically mayors by default, but possibly other town ranks,) can set a list of Outlaws. Outlaws are set using ‘/own outlaw [add/remove] [name]’ and the command requires the towny.command.town.outlaw permission node. Outlaws can be any player and do not have to be in a town or nation. If the newly-minted outlaw is a member of your town they will be kicked. Towns that have themselves set to Open-status (anyone can join using the ‘/town join’ command,) can use the outlaw list to prevent these players from joining their town freely. Players that enter into a town where they are considered to be an outlaw will see a warning-title-message informing them. If a player is online and they are made into an Outlaw they will see a message in chat.

Outlaws can be jailed if they die in the town where they are considered to be an outlaw. This requires the jail.is_jailing_attacking_outlaws option in the Towny config.yml to be set to true. It also requires the person who’s done the killing to have the towny.outlaw.jailer permission node. It also requires the town to own at least one jail plot. By default only Mayors, Assistants and Sheriff ranks have the towny.outlaw.jailer permission node.

A town member can view their town’s outlaw list using /town outlawlist. Anyone can view any town’s outlawlist using /town outlawlist {townname}>/tt>

## Nations
A nation is a collection of towns (or just one town) with one town as the capital. The mayor of that capital is the king. A nation can join the war event, as well as ally other nations. A nation also has it's own bank. It can also tax the towns that belong to it. Nations can also have a spawn reached using /nation spawn which if the nation is considered 'Public' can be reached by nearly any non-enemy players. The nation spawn can be restricted to the capital in the config.yml at global_nation_settings.capital_spawn otherwise the spawn point can be anywhere in the nation.

Two nations can decide to join in an alliance, which allows them to be protected from friendly fire, help on each others plots (if the plot's perm line allows allies,) and to help each other in war.

As of 0.91.0.0, you may restrict nation alliances to be 2-way only. So that Nation A cannot consider Nation B an ally unless the Nation B also considers Nation A an ally. You may turn this setting on in the config: war.disallow_one_way_alliance, which defaults to false.

Also, as of 0.91.0.0, you may restrict who can create, join and maintain a nation by requiring a minimum number of residents. See the Global Town Settings section of the config.yml.

As of 0.92.0.0, you may set a maximum distance between the nation capital and towns which are allowed to join the nation. See the Global Town Settings section of the config.yml.

As of 0.93.0.0, nations can grant a NationZone which surrounds the towns which are members. This is enabled at global_nation_settings.nationzone.enable in the config.yml. NationZones are just like normal wilderness except the only players which can modify the area are members of the nation. This can be useful to prevent greifing near to towns who have a nation. NationZones can be increased in size by increasing the population of the nation using the NationLevels in the config.yml, you can optionally make the capital town have a larger NationZone. NationZones can be disabled during war time in the config.yml at global_nation_settings.nationzone.war_disables.

Nations can grant many perks to their towns which can increase as the nation population increases, these include:

    Bonus townblocks to be claimed.
    Cheaper town upkeep costs.
    Larger surrounding NationZones.
    An increased outpost limit. 

## Kings
Kings lead Nations and are the mayor of the capital city.

Kings can decide which ranks their residents fall into, in their nation. This can be a Nation Assistant or any other custom ranks created by the server admin in the townyperms.yml file. Kings can see the available ranks using /nation ranklist command. Players are ranked using /nation rank {add|remove} {playername} {rankname}. A player can have more than one rank assigned, allowing admins to create diverse nation-roles such as bankers, inviters for the king to choose for their trusted residents.

Kings have the ability to set titles (prefixes) and surnames (postfixes) to the residents of the towns they have in their nation. This is done with:

    /nation set title {name} titlegoeshere
    /nation set surname {name} surnamegoeshere

Typing the commands with nothing after the player's name resets the title or surname to blank.

# Starting a Town
Mayors start towns using the command /town new {townname}. The townblock they are standing in will be the home block for the town, the exact spot/position will be the spawn point for the town.

More townblocks can be claimed using /town claim. These townblocks need to be directly adjacent to already claimed townblocks.
Joining Towns

There are two ways to join towns, the first is by being invited by a Mayor or a Town assistant. The second it by joining an open town.

Mayors and assistants can add players to their town with the command /town add {playername}. The player will receive a prompt to either /accept or /deny the invitation.

Mayors can set their towns to open using /town toggle open. A player who isn't in a town already can use the command /town join {townname} to join open towns.

When residents join towns they increase the number of townblocks accessible to the mayor for claiming.
Plot System of Land Ownership

# Town Blocks
Towny provides a server admin a hands-off approach to block-protection. Block protection is broken down into plots of land, called townblocks, which by default are 16x16x256 (the full height of the world.) Townblocks are claimed by town mayors who can then sell/give individual plots to their town's residents.

## Buying Townblocks
Mayors can buy townblocks using /town buy bonus {amount}. An admin can set a maximum limit on how many townblocks a town can buy in the config.yml at max_purchased_blocks: '0'. The price of a bought townblock is also set in the config.yml at price_purchased_bonus_townblock: '25.0'.
Using this feature, mayors can grow their town without needing new residents.
Plot Types

Players can use /town plots {townname} to view the counts of various plot types in a town.

Towny post-0.75 has added plot types besides the default. This is to give mayors more control over their towns.

As of now there are:
Default Plots

These plots do not need any specific command to be designated.
They are put up for sale with /plot forsale {$$}.
A plot which is not of default type can be reset to a default plot with /plot set reset.
Shop Plots

Shop plots are designated with /plot set shop
A mayor can use /town set shopprice {$$} to set how much shop plots are sold at by default. This can be overriden when a mayor puts the actual plot up for sale with /plot forsale {$$}.
A mayor can also charge an additional shoptax with /town set shoptax {$$}. This tax is charged in addition to the normal plottax.
Arena Plots

Arena plots are designated with /plot set arena.
PVP is on all the time in arena plots as well as friendly-fire damage. Town health regen is also disabled in arena plots.

## Embassy Plots
Embassy plots are designated with /plot set embassy
A mayor can use /town set embassyprice {$$} to set how much embassy plots are sold at by default. This can be overriden when a mayor puts the actual plot up for sale with /plot forsale {$$}.
A mayor can also charge an additional embassytax with /town set embassytax {$$}. This tax is charged in addition to the normal plottax.
An embassy plot can be bought by any player, whether they are in a town or not. The townblock remains owned by the host-town and a mayor from the host-town can take the plot from the owner at any time.
Embassy plots can also be changed into shop plots, allowing for larger shop towns, where many different towns' players can set up shops.
When a player leaves a town they do not lose ownership of their plots if those plots are set to be Embassy plots.

## Wilds Plots
Wilds plots are designated with /plot set wilds
A wilds plot allows residents to destroy the blocks found on the wild ignore ID list. This includes ores, trees, flowers, mushrooms and other harvestable blocks by default. It does not include stone, dirt, grass and other terrain blocks.

It is useful for creating tree farms, and protecting the terrain around a town, while still allowing residents to cut trees and explore caves.

You can also set allies or outsiders perms if you want non-town-members to use the Wilds plots.
Inn Plots

Inn plots are designated with /plot set inn
An Inn plot allows anyone to use a bed to set their '/res spawn' and spawn on death. The Inn plot will still deny a player who is in a nation declared as an enemy by your nation.
For them to function deny_bed_use: 'true' must be set in the config.yml
Jail Plots

Jail plots are designated with /plot set jail

    Players can become jailed if:
        The player's mayor/sheriffs send them to jail.
        An attacker who attacks a town which considers him an Enemy (Nation-relationship) dies in that Town. He is sent to the first available Jail plot of the defending town.

    Jailed players become unjailed if:
        they leave their town and become a nomad,
        the mayor/sheriff unjails them,
        the player pays a bail amount to the town which jailed them, (using: /resident jail paybail)
        they manage to escape the jail plot and the town and get into Wilderness.

    Jailed players cannot teleport.
    Jailed players cannot use Ender Pearls unless enabled in the config.
    Jailed players who die are sent back to their prescribed jail plot.
    Jailed players do not give monetary payouts when they are killed.
    Jailed players show their jailed status in the /res [playername] screen, along with the town they are jailed in.
    It is suggested you make a new town rank in the townyperms.yml called Sheriff, and give that rank the towny.command.town.toggle.jail node. Newly generated townyperms.yml files will contain this rank by default.

## Farm Plots
Farm plots are designated with /plot set farm

A Farm plot players to only build/destroy blocks designated in the Towny Config.yml at global_town_settings.farm_plot_allow_blocks. By default this list includes "LONG_GRASS, DOUBLE_PLANT, YELLOW_FLOWER, RED_ROSE, PUMPKIN_STEM, MELON_STEM, BEETROOT_BLOCK, CARROT, POTATO, CROPS, MELON_BLOCK, PUMPKIN".

Who can build/destroy these blocks is still determined by the plot's perm line seen in the /plot perm screen. This means that if B=rao, anyone can plant/place the allowed blocks in the plot. If the B=r-- then only town residents can plant/place the allowed blocks.

Farm plots also allow town residents to kill animals in the plot. The list of animals is set in the config at global_town_settings.farm_animals. By default this list includes "PIG,COW,CHICKEN,SHEEP,MOOSHROOM".
Bank Plots

Bank plots are designated with /plot set bank
Bank plots can be used to limit town and nation bank depositing/withdrawing. By default this setting is off but can be turned on at bank.is_banking_limited_to_bank_plots in the config.yml
Bank plots are more useful for other plugins which would want to limit their banking features to within Towny bank plots.
Outposts

Normally townblocks are claimed around the home block, always connected to the town. To claim a townblock out in the wilderness, a mayor or assistant must claim an outpost.

The outpost list can be viewed by using /town outpost list command. 

## Selling Land

Land is sold by Mayors to Residents that are a part of their town. using_economy: true must be set in config.yml in order for costs to be applied. Mayors have a command used in game to set the cost of all the plots that are set for sale hence-forth.

    /town set plotprice {$}
        This sets the cost of newly-set-for-sale plots, already set-for-sale plots keep their costs. If it is not set, the plots will cost $0 by default.

To put a plot up for sale a mayor, while standing in the plot, type /plot forsale {optional cost} The resident would then type /plot claim while standing in the plot to buy it.
Using the Maps

The map in towny displays the grid system of plots. The map can be viewed once using /towny map one time or you can set the map to show every time you move from one block to another:

    Use /resident toggle map to turn it on or off.

A large version of the map can be seen using /towny map big.
Plot Regeneration & Unclaimed Plots

There are 4 options for affecting townblocks/plots.
Reverting unclaimed townblocks to their original state on unclaim

When a town plot is unclaimed (by a player or through upkeep) it will slowly begin to revert to a pre town state. Blocks will slowly change back to whatever blocks we're present at the moment the town block was claimed. A townblock must revert completely before the snapshot of the townblock is removed. If townblock is reclaimed mid-revert, a new snapshot is not taken and if the townblock is unclaimed again it will revert to the original snapshot.

Plot-Owners' and Mayors' /plot clear command

A feature available only to Town Mayors on public town land: /plot clear. This command is meant to be used after a plot was personally owned by a resident, who either moved to another plot or left town. By default this list includes only signs, useful for mayors to remove sign-protection on doors, chests, furnaces, dispensers and trapdoors given via Lockette or Deadbolt.

# How Towny Lets Players Protect Their Blocks

Towny's genius is the way it lets players protect themselves. An admin doesn't need to go around protecting land for players, and players can't run rampant claiming massive amounts of land without working for it and building their towns.

The first concept you need to digest are the 4 perm-types and 3 groups.
Towny Plot Perms

There are 4 permission-type values, which can be set for personal plots and for town plots as well (town permissions can be set by the mayor and affect plots who are not owned by any player.) The basic command for this is either /resident set perm or /town set perm followed by the proper flags for each permission.

Available in Towny 0.77.0.0 and onward are per-plot permissions. Plots start with the default settings for plot perms (be it a resident-owned or town-owned plot,) but the owner of the plots can set different perms to different plots. To view a plots perm type /plot perm and to set a plots' perms use /plot set perm.

Default permissions are viewable by typing either /resident for personal plot perms or by typing /town for town permissions.
Perm-Types

The 4 permission-types available are Build, Destroy, Switch and Itemuse.

    Build allows players to add blocks in your town/plot.

    Destroy allows players to remove blocks in your town/plot.

    Switch covers the use of:
        dispensers,
        noteblocks,
        chests,
        furnaces,
        wooden and iron doors,
        levers,
        gold, iron, stone and wood pressure plates,
        stone buttons,
        trapdoors,
        jukeboxes,
        redstone repeaters,
        gates,
        trapped chests,
        redstone comparators,
        beacon blocks,
        hoppers,
        droppers,
        item frames,
        Accessing minecart hoppers, minecart chests, minecart furnaces.
        Shulker boxes
        .... or any other type of block which is clicked on in some manner.

    Itemuse covers the use of:
        water and lava buckets,
        empty buckets,
        lighters,
        bonemeal and other dyes,
        enderpearls,
        placing/destroying all minecart types,
        firecharges,
        using bottles.
        .... or any other type of item which is used in some manner.

# Perm-Groups

Each permission-type has 3 perm-groups to which the pemissions can be set for, these are displayed on your /resident perm line as FAO and stand for Friend, Ally, Outsider.
For residents the Friend group consists of a player's friend list.
For towns the perm line reads RAO, with R representing Residents (players in that town) and mayors need to use /t set perm resident blah on/off instead of /t set perm friend blah on/off
The other groups are:

    Ally
        Players from your town,
        other towns in your nation,
        and nations your nation is allied with.
    Outsiders
        Players who are not part of your town or nation or nation's allies.

All commands are found on the Wiki's Commands page.
Setting perms in-game with commands

Setting perms for your town's public land or your personal plots is easy! There are two distinct levels of protection provided by towns.
First are the town blocks, protected because they are part of a town and not owned by anyone. When you enter one of these plots from the wilderness or an owned plot the notification will show "~ Unowned".
Mayors are able to set the permission for unowned plots using the the /town set perm command. A full list of commands is on the commands page, here are some examples:

    /town set perm {on/off} - This turns on or off all permissions for all perm-types and all perm-groups.
    /town set perm ally {on/off} - This turns on or off all perm-types and for the town's allies (Towns in their nation, nations to which their nation is allied with.)
    /town set perm resident build {on/off} - This turns on or off all permissions for building done by residents of the town.

Second are the town blocks owned personally by a resident of a town. A resident is able to set the permission for unowned plots using the the /resident set perm command. A full list of commands is on the commands page, here are some examples:

    /resident set perm {on/off} - This turns on or off all permissions for all perm-types and all perm-groups.
    /resident set perm friend {on/off} - This turns on or off all permissions for the resident's friend list.
    /resident set perm ally {on/off} - This turns on or off all permissions for all perm-types to the resident's ally list. This consists of the resident's fellow townmembers, their nation's fellow towns and their nation's allied nations.
    /resident set perm outsider switch {on/off} - This turns on or off permissions for switch use by outsiders.

Lastly, don't forget those are just the defaults for plots, any owned plot can be set with it's own individual perms:

    /plot set perm {on/off} - This turns on or off all permissions for all perm-types and all perm-groups on the plot which is being stood in.
    /plot set perm friend {on/off} - This turns on or off all permissions for the resident's friend list on the plot which is being stood in.
    /plot set perm ally {on/off} - This turns on or off all permissions for all perm-types to the resident's ally list. This consists of the resident's fellow townmembers, their nation's fellow towns and their nation's allied nations. This affects the plot which is being stood in.
    /plot set perm outsider switch {on/off} - This turns on or off permissions for switch use by outsiders on the plot which is being stood in.

Mayors can changed the protection of their town with the following commands:

    /town toggle explosion
    /town toggle fire
    /town toggle pvp
    /town toggle mobs

Mayors and Residents can change each of their plots individually using these commands:

    /plot toggle explosion
    /plot toggle fire
    /plot toggle pvp
    /plot toggle mobs

Per-plot toggles are overridden by a mayor's town toggles.
The preceding commands by themselves will change the perm line seen from /town or /res. They will also change any plots that were using the previously-set default perm line (town-owned or player-owned plots.)
They will not change plots which were not set to the default perm line see in /town or /res. In order to change all plots a mayor or resident must use the following command, which will propagate the current perm line seen in /town or /res to ALL plots owned by the town or resident.

    /res set perm reset - Propagates the perm line in /res to ALL plots owned by that resident.
    /town set perm reset - Propagates the perm line in /town to ALL town-owned plots owned by that town.
    These commands also affect the /town toggle and /plot toggle settings.

Protection Additions Found in Towny Advanced

New in Towny Advanced (0.72+) are three new protection types, anti-explosion and anti-firespread and piston-protection.

On the town level, a mayor can set these flags using:

    /town toggle explosion
    /town toggle fire

Explosion protection stops all explosions. This stops TNT, TNT cannons and creeper explosions.

Firespread protection stops all fires from spreading, including lava, lightning and lighters.

Piston-protection allows pistons to operate between similarly owned townblocks or wild areas.
How Towny Controls PVP Combat

Towny affects PVP combat, deciding who can be damaged where and by whom.
Friendly-fire

By default Towny disables friendly-fire between townmembers, nationmembers and residents whose nation considers the attacker's nations an ally. Friendly fire can be disabled in the config.yml friendly_fire: 'true' by setting it to false. The friendly-fire settings affects all worlds in which towny is enabled.
Plot, Town and World PVP Settings

Plots, Towns and Worlds all have PVP settings, here is how they work.
World PVP Settings

World settings for PVP are controlled using in-game commands

    /townyworld toggle pvp
        This command disables and enables PVP world-wide. If you type /tw you will see will see a red {PVP} next to the name of the world at the top of the output. If PVP is off in the world, no pvp combat can occur, even in Arena plots.
    /townyworld toggle forcepvp
        This command forces pvp on world-wide, disregarding any plot or town pvp settings. Friendly-fire is still obeyed.
        As of Towny 0.93.0.0 there is a new config.yml option at global_town_settings.homeblocks_prevent_forcepvp which can be enabled to stop forcepvp from affecting town homeblocks.
        There is a way to override forcing pvp on in towns. Navigate to the Towny\Data\Towns\ folder and open the townname.txt file. Find the adminDisabledPvP flag and set it to adminDisabledPvP=true This is useful for forcing pvp on worldwide but leaving it off in a spawn-town.

Town PVP Settings

Towns pvp settings are controlled using this in-game command

    /town toggle pvp
        This toggles pvp on and off town-wide.

Plot PVP Settings

Plots can have their pvp status controlled individually with this in-game command

    /plot toggle pvp
        This toggles a single plot's pvp status.

Money
Taxes and Upkeep

Taxes and Upkeep are two seperate functions with to different results. using_iconomy: true must be set in config.yml in order for Taxes and Upkeep to be applied. Taxes and Upkeep are charged at the same time, each 'Towny Day' or each time an admin type /townyadmin newday. The time of a 'Towny Day' can be set in config.yml at day_interval: 1d and by default is 24 real-life hours. Any one can check how long until the next day starts by using /towny time.
Taxes

Taxes are collected on the town level from residents and on the nation level from towns.
The config.yml has an entry to turn taxation on or off at daily_taxes: true
Any player can check the taxes which apply to them with the ingame command /res tax
Town mayors can use two commands to set their taxrates.

    /town set taxes {$}
        This can be either a flat rate (ex: 10) or a percentage.
            Toggling taxes from flatrate to percentage is done using /town toggle taxpercent
            Flatrate:
                This charges each resident of a town the same amount. Setting it to 10 would charge each resident each 'Towny Day'.
                If a resident can't pay his town tax when using flatrate taxation then he is kicked from the town.
            Percentage:
                This charges a player a percentage of their money. If a player has no money left, he pays no taxes and is not kicked from the town.
    /town set plottax {$}
        This charges each resident of a town for each plot they own. Setting it to 10 would charge Miner Steve 40 dollars if he owned 4 plots.
        If a resident can't pay his plot tax he loses his plot.

Nation leaders can use one command to set a tax on their towns.

    /nation set taxes {$}
        This charges each town that is a member of the nation. Setting it to 100 would charge each town's townbank 100 each 'Towny Day'.
        If a town can't pay it's tax then it is kicked from the nation.

Admins can set options in the config.yml for controlling maximum/minimum tax amounts on towns. There is max_tax_amount which defaults to 1000 and max_tax_percent which defaults to 25%. Which one is used depends on how the town is taxing, a flat rate or by percentage. town.default_taxes.minimumtax sets the minimum tax required when mayors use the '/t set taxes' command.

There are also settings for default taxes in new towns, which can set default plottax, embassy taxes, shop taxes.
How to pay landowners

A new option added to post-0.78.0.0 versions of Towny allows you to pay players money each day, based on the number of plots they own.
To use this do the following:

    Set a negative town upkeep and enable use_plot_payments: true in the config.yml
    At a new day the negative upkeep will be used to calculate the towns upkeep, but instead of taking it from the town, it will be divided between the plot owners.
    These funds are paid by the server, not the town.

Upkeep

Upkeep collection can be set on towns and on nations seperately. Upkeep money is taken from townbanks and nationbanks and removed from the game. You can set the upkeep amounts to negative numbers to pay towns and nations instead of charging them.
Upkeep is used by a server admin to remove inactive towns and nations from the server. Setting the upkeep to a negative number gives the town or nation-banks that amount each new day.
Upkeep is set in config.yml with two flags:

    price_nation_upkeep: 100.0
        The server's daily charge on each nation. If a nation fails to pay this upkeep, all of it's member towns are kicked and the Nation is removed.
    price_town_upkeep: 10.0
        The server's daily charge on each town. If a town fails to pay this upkeep, all of it's residents are kicked and the town is removed.

Upkeep can be modified in the config.yml to affect different-sized towns differently.
There are two ways to calculate the upkeep using the upkeep modifier found in the townLevel and nationLevel lines. By default the townLevel and nationLevel lines use the resident-count to determine upkeep via the upkeep modifier. The other option is to base it off plot-count rather than resident count. If you would like to set it based on plot-count set town_plotbased_upkeep:true in your config.yml.
More information on the townLevel line and how to configure it is here.
Town and Nation Banks

Towns and Nations both have banks, to which any resident can deposit money but only town mayors and nation kings (and assistants) can withdraw from.

Any money collected via taxes is deposited to the nation/town bank. When a town needs money, to claim a townblock or an outpost, it is taken from the townbank.

Since mayors and kings can deposit money to their respective banks, some servers will find that mayors and kings shield their wealth from plugins that take a players money for dying from pvp combat.

To prevent townbanks from being exploited an admin can use two options:

    Admins can set a cap on a town/nation banks at town_bank_cap and nation_bank_cap in the config.yml.
    Admins can use '/ta toggle withdraw' to prevent mayors and kings from removing money from their bank.

As of Towny 0.82.0.0 and onwards the cap on banks is a hard cap and does not allow any money to be added to the town/nation banks if it would put the bank over the limit. This does not remove money from town/nation banks which are already over the limit.

#Towny War

There are two distinct towny war modes. Flag war is no longer supported or receiving updates.
/ta toggle war (Event War)

Towny war is activated by a server admin using /townyadmin toggle war, there is a configurable 30 second countdown and then War begins.

Using_economy must be set to true in the config.yml for an event war to begin.

During war Nations fight each other. Towns without a nation are not included, cannot score points and cannot have their townblocks griefed. The config has the option towns_are_neutral: 'true' if you would like nation-less towns to still be able to fight and be attacked (but still not score points.)

Nations can also pay a daily Neutrality cost to avoid taking part in a war. The cost of neutrality is set in the config.yml using price_nation_neutrality: 100.0. In this example, a nation would pay 100 dollars from its nationbank each 'Towny Day'.

Useful during war is the '/towny war hud' which will make a scoreboard appear for the player, which details points and properties of the townblock they are standing in.

Also useful is the '/towny war participants {page #}' command. It shows a list of towns and their nation who are in the war event.The list highlights enemies, allies and capital towns.

While war is in effect, each competing town has a health points property attached to it. Normal townblocks have an HP of 60 while Home Blocks have 120 points by default. This can be changed in the config. A townblock loses HP by enemy-nation residents standing within the townblock. When a townblock has lost all HP and fallen the town which the attacker belongs to gains one townblock and points to their War Score.

When a townblock is under attack, fireworks appear above. Red for damage, red creeperhead for a won townblock, and green when a townblock is being healed by a defender. Fireworks can be turned off in the config at war.event.plots.firework_on_attacked.

As of Towny 0.92.0.0 when players are killed in a town where they are considered to be enemies in the war, they may be sent to the town's Jail. This is configurable at jail.is_jailing_attacking_enemies: 'false'. If the jail plot is attacked and has its HP reduced to 0, any prisoners-of-war imprisoned there will be let free in a 'jailbreak'. POWs are also freed if the town they are kept in falls out of the war.

War allows for a great deal of customizability when it comes to griefing. The config's WarzoneBlockPermissions EditableMaterials section can be used for Event war as of Towny 0.92.0.0. This means you may set which blocks can be placed and broken by players in the war. By default that list includes: tnt,fence,ladder,wood_door,iron_door,fire. Switch, Item_use, Fire and Explosion protections can be overriden during Event War as well. explosions_regen_blocks: 'true' will determine whether the explosion-griefing is permanent. If you would like to bybass the WarzoneBlockPermissions fine-grained approach and allow anyone to do anything during war you can set the the config's war.event.allow_block_griefing option to true.

By default, only townblocks on the edge of the wilderness can be attacked first, this is optional in the config.

A Town can be knocked out of a war when their Home Block falls or if their Mayor is killed. A Nation can be knocked out of a war if its capital city is knocked out of the war, or if the King is killed.

Points in war given for the following:

    A enemy killed: 1
    A townblock stolen: 1
    A town knocked out of the war: 10
    A nation knocked out of the war: 100

Towny war ends when there is only one nation who's Home Block has not been conquered or when the admin toggles war off. Although the townblocks are restored at the end of war, the damage from any griefing is permanent.

_Disclaimer: The contents of this page are a modified version of the original Towny wiki provided by [Palmergames](http://towny.palmergames.com)._