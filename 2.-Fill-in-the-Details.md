## Mission Information and Parameters
Mission parameters and descriptions can be set in the editor, they can also be set in the `description.ext` file. We will be doing the latter.

Open the *description.ext* file from your mission folder. Follow the inline comments to change the details. Example as shown below:

```
/*
 * MISSION INFO - Update this for your mission
 *
 */

author = "XDF Mission Team";
OnLoadName = "XDF Base Mission";
onLoadMission = "Template mission";
// if mission picture is available
//loadScreen = "mission.paa";

class Header
{	
	gameType = Coop;
	minPlayers = 1;
	maxPlayers = 16;
};

onLoadIntro = "Template mission";
onLoadMissionTime = 0;
onLoadIntroTime = 0;
// Minor versions are for testing e.g. v0.1, major version for actual gameplay e.g. v1
briefingName = "COOP 1-16 XDF Base Mission v0.1";
briefing = 0;
respawn = 3;
respawnTemplates[] = {"MenuPosition"};
respawnButton = 1;
respawnDelay = 30;
respawnOnStart = -1;
disabledAI = 1;
corpseManagerMode = 1;
corpseRemovalMinTime = 1200;
corpseLimit = 10;
wreckManagerMode = 1;
wreckRemovalMinTime = 1200;
wreckLimit = 10;

enableDebugConsole = 1;
allowFunctionsLog = 1;
```

If you are using more advanced setup and need to include your own definitions, put them below the `MISSION SPECIFIC` section. For more information on this file check the BI wiki [here](https://community.bistudio.com/wiki/Description.ext).

## Naming Your Mission File
Try to stick with this convention to keep the server files consistent. `[Unit]_[Name of mission]_v[Version number].[Name of map].pbo e.g. XDF_Op_Spiderweb_v2.taro_huntingGrounds.pbo`

>**NOTE:** Use underscores instead of spaces and dots in the save name, version start with 'v'. Version number with decimal denotes a test mission. Versions for game night should always be whole numbers.