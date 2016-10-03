***
### ***___Border File___***
````````
damage (hearts): 2       <- indicates how much the border will damage you.
delay (min): 10          <- indicates in which interval the border will shrink.                        
moving distance: 500     <- indicates how far the border will move in every interval.
size: 3000               <- indicates how big the border is in the beginning of the game.
shrinks: true            <- decides if the border will shrink or not.
````````

***
### ***___Confirm File___***
````````
Name: '&cConfirm!'                   <- sets the name for the inventory to confirm the purchase of a kit!
Accept:                           
  Material: stained glass pane:5     <- sets the item which will be used to confirm the purchase (Material:damage).
  name: '&aConfirm!'                 <- sets the name of this item.
Denied:
  Material: STAINED_GLASS_PANE:14    <- sets the item which will be used to deny the purchase (Material:damage).
  name: '&cDeny!'                    <- sets the name of this item.
````````

***
### ***___Crates File___***
The following is only a part of this config. The rest is the same just with other crates!
````````
GUI:                             
  Name: '&5Crates'                    <- sets the name of the inventory to show your crates.
Open GUI:
  Name: '&5Crate &7: [crateName]'     <- sets the name of the inventory when a crate is opended.
Crates: true                          <- indicates if crates are enabled.
Crate:
  Item: chest                         <- sets the item to open up the inventory to show your crates.
  Item Name: '&5Crates'               <- sets the name of this item.
  Item slot: 4                        <- sets the slot of this item.
CustomCrates:
  normal:                             <- the rarerity (do not edit this!).
    name: normal                      <- the name of the rarerity (edit this instead!).
    rarerity: NORMAL                  <- the rarerity (you can replace it with other rareritys)
    item: ender chest                 <- the item of the rarerity to be displayed inside the inventory which shows all your crates.
    content:
    - '&aPreview'                     <- a kit called "Preview" in green can be inside this crate. (You've had to add your own kits(from kits.uhc) there).
    - '&6food_and_life'               <- another kit called "food and life" in gold can be inside this crate.
    dropChance: 0.1                   <- indicates the chance that this crate drops on a kill (default : 10%) (100% = 1 / 1% = 0.01).
    color: '&f'                       <- the prefix of this rarerity
````````

***
### ***___Deathmessage File___***
The following is only a part of this config. The rest is the same just with other messages and reasons!
````````
'[entity] is a mob': a mob                        <- sets the deathmessage when the player dies through a mob.
Player:
  died:
    reason:                                       <- below are listed all death reasons.
      tnt:                                        <- the reason itself (here: When a player dies through tnt).
      - '&7[player] stand to near to &ctnt&7!'    <- you can here add new Deathmessages which will be random send when a player dies.
      - '&7[player] blew up!'                     <- just another deathmessage.
````````

***
### ***___Drop File___***
The following is only a part of this config. The rest is the same just with other drops and mobs!
````````
Deathchest: true           <- indicates if a deathcest will be spawned when the player dies.
Player:                    <- below are listed the drops of a player
- gold ingot:1-8:0:1.0     <- indicates the item which will be dropped (Material : min-max amount to drop : damage of the item (e.g for wool) : chance of dropping the item (1.0 = 100%)).
- skull item:1-1:3:1.0     <- you can add multiple items to drop with just a new line.
Pig:                       <- below are listed the drops of a pig, etc.
- grilled pork:1-3:0:0.5  
- pork:1-1:0:1.0
````````

***
### ***___Kits File___***
The seconds part below 'Kit:' is only a part of this config. The rest is the same just with other kits!
````````
GUI:
  Name: '&6Kits'                                    <- sets the name of the inventory to choose/buy your kit.
Preview GUI:
  Name: '&3Preview&7: [kit]'                        <- sets the name of the inventory to preview the kit.
  Next page: '&aNext Page'                          <- sets the name of the item to switch to the armory section (where you can see the armor of the kit).
  Previous page: '&cPrevious Page'                  <- sets the name of the item to switch to the inventory section (where you can see the inventory of the kit) .
Kits: true                                          <- decides if kits are enabled.
Kit:
  Item: IRON SWORD                                  <- sets the material of the item to open the inventory to choose your kit .
  Item Name: '&6Kits'                               <- sets the name of this item.
  Item Slot: 0                                      <- sets the slot where this item should be placed in your inventory.
'&6food_and_life':                                  <- a new kit called 'food_and_life' in gold (it will be displayed with spaces instead of underscores).
  GUI:                                             
    Slot: 0                                         <- the slot of the item of the kit inside the inventory to choose your kit.
    Block: GOLD_ORE                                 <- the material of the item of the kit inside the inventory to choose your kit.                     
  price: 0                                          <- the price of the kit.
  Contents: 41;0#t@320:a@64;1#t@14:a@64;2#t@278;    <- the items of the kit.
````````
***
### ***___Lobby File___***
````````
Lobby: false          <- indicates if players can leave to the lobby with an item (Bungeecord only).
Item: redstone        <- sets the item to leave to the lobby.
Item name: '&cLeave'  <- sets the name of this item.
Item slot: 8          <- sets the slot of this item.
````````

***
### ***___Options File___***
````````
Prefix: '&7[&6UHC&8-&6Remake&7] '                                              <- sets the prefix which should be used.
Spectator Prefix: §7[§4X§7] §c                                                 <- sets the prefix for the spectatorchat.
Restartmessage: '&7The Server has stopped. Now loading a new round of UHC.'    <- sets the kickmessage/ message when your unable to join.
Bungeecord: false                                                              <- indicates if players should be send to a lobby and not been kicked from the whole server.                                                     
Bungeecord Fallbackserver: lobby                                               <- sets the name of the server they should be seend to.
MySQL: true                                                                    <- indicates if a mysql database will be used to store the players data or a simple file.
Soup: false                                                                    <- decides if you can heal yourself with soups or not.        
debugging: true                                                                <- decides if debug messages will be printed out.
Spawndispersal: 20                                                             <- sets the scattering of the players around the set spawnlocation inside the uhc world.
Remove Attack Cooldown: true                                                   <- indicates if the pvp will be like 1.8 or not.
Pregenerate World:
  enabled: true                                                                <- indicates if the world should be pre-loaded
  size: 1000                                                                   <- indicates how far the world should be pre-loaded
Tracker:                                                              
  equip: true                                                                  <- decides if a player will become a compass to track other players when the game starts.
  name: '&dTracker'                                                            <- sets the name of the tracker.
Lobby:
  as schematic: false                                                          <- decides if the lobby will be pasted or if it is a static one.
  filename: grass                                                              <- sets the schematic file which should be used to paste the lobby. (Only .uhcSchem files are allowed!)
  spawnblock:
    type: diamond block                                                        <- sets the block on which the players will spawn
    lower: '5'                                                                 <- spawns the players higher by the setted value.
Status MOTD: true                                                              <- decides if a motd will be set for every status of the game.
Minimum players: 12                                                            <- sets the minimum amount of players to start the game            
Maximum players: 64                                                            <- sets the maximum amount of players to play.
Points + on kill: 50                                                           <- sets the points which will be added when a player makes a kill.
Points - on death: 25                                                          <- sets the points which will be removed when a player dies.
Points + on win: 500                                                           <- sets the points which will be added when a player wins the game.
Coins + on kill: 50                                                            <- sets the coins which will be added when a player makes a kill.
Coins - on death: 25                                                           <- sets the coins which will be removed when a player dies.
Coins + on win: 500                                                            <- sets the coins which will be added when a player wins.
Command on kill: ''                                                            <- sets the command which will be executed when a player makes a kill (leave blank to do not execute a command).
Command on death: ''                                                           <- sets the command which will be executed when a player dies (leave blank to do not execute a command).
Command on win: ''                                                             <- sets the command which will be executed when a player wins (leave blank to do not execute a command).
````````

***
### ***___MySQL File___***
````````
username: root          <- sets the username to access the database.
password: password      <- sets the password to access the databse.
database: localhost     <- sets the database which should be used.
host: localhost         <- sets the server where the database is located at.
port: '3306'            <- sets the port of the database.
````````

***
### ***___Recipes File___***
The following is only a part of this config. The rest is the same but with other Materials to craft.
````````
Golden Apple-0-1:       <- sets the item which should be crafted (material - damage - amount)
  Line:
    top: g g g          <- sets the top of the crafting grid line with variables
    mid: g S g          <- sets the middle of the crafting grid line with variables
    bottom: g g g       <- sets the bottom of the crafting grid line with varianles
  variables:
  - g = gold ingot:0    <- define the variable 'g' with the item and his damage (variable = material:0)
  - S = skull item:3    <- define the variable 'S' with the item and his damage (variable = material:0)
````````

***
### ***___Scenario File___***
The following is only a part of this config. The rest is the same but with other scenarios.
````````
Scenarios enabled: false                    <- decides if the scenarios are enabled.
Scenarios Item: Paper                       <- sets the item to see which scenarios will be played.
Scenarios Item Name: '&cScenario&7: &c-'    <- sets the name of this item ('-' will be replaced with the scenario name)
Scenarios Item Slot: 0                      <- sets the slot of this item
Scenarios:                                  <- below are listed all scenarios which are currently available
  half ores:                                <- the name of the scenario (do not edit!)
    enabled: true                           <- indicates if the scenario can be played or not
    name: half ores                         <- sets the name of the scenario (can be with colorcode '&')
````````

***
### ***___Scenario help File___***
Don not worry if there is only one scenario added. You have to add them manually. You can see all scenario names inside the scenarios.uhc file and there descriptions on this websize: https://goo.gl/JeE5WF.
````````
half ores: "&7Only every &csecond &7ore is &cdropped&7! \n &7Only Ores!"  <- sets the description which will be displayed when a player runs the command 'informations' or when he looks at lore of the scenario item in his inventory. (If a scenario doesn't stand in there it won't have any lore). 
````````

***
### ***___Scoreboard File___***
The following is only a part of this configuration. The rest is the same just with other entries to the scoreboard.
````````
Lobby:
  show:
    scoreboard: true                     <- decides if the lobby scoreboard should be displayed.
    kills: true                          <- decides if the kills entry should be displayed.

    etc...

  message:
    identifier ([i]): '&7>'              <- sets the message between word and value (e.g  &cKills(word) [i] [kills](value)).
    kills: ' &cKills [i] [kills]'        <- sets the message for the kills entry.

    etc...

  title: '&7>-= &aLobby &7=-<'           <- sets the title for the lobby scoreboard.
Ingame:
  show:
    scoreboard: true                     <- decides if the ingame scoreboard should be displayed.
    alive: true                          <- decides if the alive entry should be displayed.
    
    etc...

  title: '&7> &cIngame &7<'              <- sets the title for the ingame scoreboard.
  message:
    alive: ' &aAlive &7> [alive]'        <- sets the message for the alive entry.

    etc...
````````

***
### ***___Scoreboard construct File___***
The following is only a part of this config. The rest is the same but with other values. A list of all valid values is under this configuration.
````````
Lobby:                   <- same for ingame but other values
  lines: 16              <- idicates how many lines the scoreboard should have
  line: 
    '16': '[out]'        <- indicates that the 16th. line will not be set
    '15': '[bar]'        <- indicates that the 15th. line will be a bar entry
    '14': '[blank]'      <- indicates that the 14th. line will be blank. Without any Entry.
    '13': '[kills]'      <- Indicates that the 13th. line wille be a kill entry.
````````
Here a now following all valid values. (Remember values always have to be in brackets like them []).
Entrys are always the value which is defined inside the scoreboard.uhc file.
````````
Both:  
  out = line will not be set
  bar = bar entry
  blank = line will be set but without any entry
Lobby:
  kills = kills entry
  deaths = deaths entry
  coins = coins entry
  points = points entry
  kit (or) scenario = kit (or) scenario entry
  team = team entry

Ingame:
  alive = alive entry
  specs = specs entry
  kit = kit entry
  team = team entry
  center = center entry
  border = border entry
  time infos = time infos entry
````````

***
### ***___Spectator File___***
````````
GUI:
  Name: §aTeleport            <- name of the inventory where all alive players are listed.
Spectator:
  Item: magma cream           <- item to open this inventory up.
  Item Name: '&cTeleporter'   <- name of this item.
  Item Slot: 4                <- slot where this item should be placed
````````

***
### ***___Status File___***
````````
State:
  Lobby: '&alobby'                       <- name which should be displayed in tab when the status of the game is the lobby
  Period of peace: '&dperiod of peace'   <- name which should be displayed in tab when the status of the game is the period of peace.
  Warmup: '&bwarmup'                     <- name which should be displayed in tab when the status of the game is the warmup.
  In game: '&cin game'                   <- name which should be displayed in tab when the status of the game is ingame.
  Deathmatch warmup: '&3DM - warmup'     <- name which should be displayed in tab when the status of the game is the deathmatch warmup
  Deathmatch: '&4Deathmatch'             <- name which should be displayed in tab when the status of the game is deathmatch
  End: '&8Restart'                       <- name which should be displayed in tab when the game is about to restart
````````

***
### ***___Tablist File___***
````````
Header: "&b>> &cWelcome [player] &cat UHC &b<< \n &7Players:"                         <- sets the value above the players (\n to make a new line).
Footer: "&b>> &cThere are currently &4[playercount] &cplayers online &b<< \n &b>>\    <- sets the value below the players
(\n to make a new line).
  \ &cCurrent Gamestate: &4[gamestatus] &b<<"
````````

***
### ***___Teams File___***
````````
Teams enabled: true                  <- decides if teams are enabled.
GUI:.
  Name: '&bTeams'                    <- sets the name of the inventory to choose your team.
  Content Material: STAINED_CLAY     <- sets the material to choose your team.
Team:
  Item: BED                          <- sets the material of the item to open up this inventory.
  Item Name: '&bTeams'               <- sets the name of this item.
  Item Slot: 2                       <- sets the slot where this item should be placed in the players inventory.
  Chat: '@'                          <- sets the prefix for the teamchat.
Teams:
  Preview:                           <- indicates a team calles 'Preview'.
    name: Preview                    <- sets the name of this team(which will be displayed in tab/chat/scoreboard).
    prefix: '&7'                     <- sets the prefix of this team.
    data: 1                          <- sets the damage of the block inside the inventory to choose your team.
    max Players: 2                   <- sets the maxiumum amount of players which can join this team.
    slot: 0                          <- sets the slot of this block inside the inventory to choose your team.
    colored Name: true               <- indicates if the prefix of the team should be displayed.
    color:
      red: 255                       <- indicates the red percent for leather armor of this team.
      green: 255                     <- indicates the green percent for leather armor of this team.
      blue: 0                        <- indicates the blue percent for leather armor of this team.
````````

***
### ***___Timer File___***
````````
Lobby:
  lenght: 120           <- indicates the lenght of the lobby time in seconds.
Period of peace:
  length: 600           <- indicates the lenght of the period of peace in seconds.
WarmUp:
  length: 600           <- indicates the lenght of the warmup time in seconds.
Deathmatch warmup:
  length: 3600          <- indicates the lenght of the ingame time in seconds.
Deathmatch:
  lenght: 30            <- indicates the lenght of the deatjmatch countdown time in seconds.
End:
  length: 30            <- indicates the lenght of the time to restart the server.
````````

***
### ***___Unit File___***
````````
Seconds: sec   <- suffix for seconds.
Minutes: min   <- suffix for minutes.
Hours: h       <- suffix for hours-
````````