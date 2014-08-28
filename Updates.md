8/28/14
-------
Updated library to include support for new advanced match history data.

6/17/14
-------------
Everything is updated with tests! The API is fully up to date! Go use it!

6/15/14
-------------
After a long period of doing nothing the API is fully updated with tests except for static data. Static data will be done soon.

4/3/14
-----------
Started to update the library to the newest API version. It should take a couple days to get everything fully updated.

12/20/13
-----------
Updated the library to the new API version.

12/18/13
-----------
Fixed a bug where secondLastJoinDateLong and thirdLastJoinDate long could be null and cause a null reference exception. Now both are nullable. Also added function for masteries in GameConstants.

12/17/13
------------
Fixed a bug where joinDateLong would be null because if the player has not joined the team yet their joinDate will not exist.

Added summoner spell enum. Now converts spellId int's to what they are actually called. Also added tons of stuff in GameConstants. Those things aren't fully laid out yet except for masteries. Will add function for masteries probably tomorrow.

12/16/13
-------------
Added all web calls. They are all asynchronous so you can use async/await Some examples:

To get the list of champions call:  
<code>
List<Champion> champions = await creepScore.RetrieveChampions(CreepScore.Region.NA);  
</code>
This returns a List<Champion> loaded from NA

To get a summoner you could for example call:  
<code>
Summoner golf1052 = await creepScore.RetrieveSummoner(CreepScore.Region.NA, "golf1052", false);  
</code>
This returns a Summoner whos name is golf1052 from NA. This also adds the summoner to the List<Summoner> summoners field in the CreepScore class. If you call this line again it will pull the data from the already loaded list instead of the API. The boolean at the end tells the library whether or not to force load data from the API instead of checking what is already loaded.

To get a summoners rune pages you would call:  
<code>
List<RunePage> runePages = await golf1052.RetrieveRunePages(false);  
</code>
This returns a List<RunePage> for the summoner golf1052 that we loaded above. Same as before the end boolean tells the library whether or not to force load data from the API.

If you want to fully load a summoners data all at once you would call:  
<code>
Summoner golf1052 = await creepScore.RetrieveCompleteSummoner(CreepScore.Region.NA, CreepScore.Season.Season3, "golf1052", false);  
</code>
This returns a Summoner with all its fields loaded. This includes rune and mastery pages, recent games, league data, stats for normals and ranked, and team data. If the summoner is not level 30 then league data, ranked data, and team data will not be loaded. The Season argument tells the library which season to load the data from for normal and ranked stats. Season 4 hasn't started yet so only use Season 3 for now.

There are also more documentation notes in the code so read through things to see what else I've noted.