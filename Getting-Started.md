## Things You Need
* The XDF mod list from Discord
* Files from this repository (either download the [XDF-Mission-Template-main.zip](https://github.com/Pixelated-Grunt/XDF-Mission-Template/archive/refs/heads/main.zip) file or `git`)
* 3den Enhanced Mod from [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=623475643) (optional but highly recommended)
* Basic knowledge of using the 3den editor

## Copy the Compositions
Unpack the zip, copy the `compositions` directory to your Arma 3 profile directory. It should look something like:

`C:\Users\Your_Windows_Username\Documents\Arma 3 - Other Profiles\Name of your Arma 3 profile\`

## Create an Empty Mission
Start Arma 3 with the XDF mods loaded (optionally with the 3den Enhanced mod). Go to 3den editor and select the map for your mission, save it and give it a name.

After that copy all the files and folders inside the `mission_skeleton` folder from the zip file, overwrite the existing `mission.sqm`. Go back to the editor and reopen the same mission. If successful, you should see a Zeus (Game Master) module near the center of the map.
>**NOTE:** If you wait for too long between copying the files and reloading the mission. The editor might automatically save and overwrite your *mission.sqm* file. If that happens just copy it and reopen the mission again.

Depending on where you saved the mission, it should be in either:

`C:\Users\Your_Windows_Username\Documents\Arma 3 - Other Profiles\Name of your Arma 3 profile\missions\`

or

`C:\Users\Your_Windows_Username\Documents\Arma 3 - Other Profiles\Name of your Arma 3 profile\mpmissions\`

>**NOTE:** When saving the mission pick a name like XDF_Op_Name, it will keep things consistent on the server.

## Choose a Starting Point
Now you can choose the base or a starting point of the game. The Game Master module can be placed anywhere on the map.

If you've copied the compositions correctly, you should see them under the **Custom Composition** menu.

![custom_compositions](https://github.com/Pixelated-Grunt/XDF-Mission-Template/assets/165206963/93c62cb7-0fe9-42ad-bd99-acd55dcbc8d1)

Now drag the `XDF Players (16)` on the location you like. It will place down a 16 playable slots with correct call signs setup for you. Save the mission and test it by pressing **Play** > **Play in Multiplayer (MP)**.

Your **Entities** list should look something like this.

![basic_entities](https://github.com/Pixelated-Grunt/XDF-Mission-Template/assets/165206963/26c6a7ca-ed5b-481e-9595-b727ea9418c8)

>**NOTE:** The *Base (respawn_west_1)* marker can't be seen in 3d view. Go to the map view in the editor and you will need it. The position on where you place this marker controls where the players will respawn.

## Put Down a FSB
You can use one of the *FSB compositions* as our main base with existing assets like arsenals and support units pre-made. The only caveat is due to different terrains, objects from the composition might not placed on the ground properly. You can select have all or any objects that do not align and hit *Ctrl + Space* to have them automatically snap to the ground. You might still need to tweak some of them afterward.

## Place the Arsenal(s)
If you choose to use the existing *FSB compositions*, the arsenals are included. However, if you want to place your own objects then all you need is to name your arsenals in the format of `xdf_arsenal_X`, where `X` can be any strings or digits. These kind of names in Arma have to be unique.

![arsenal](https://github.com/Pixelated-Grunt/XDF-Mission-Template/assets/165206963/99171fb9-a84a-4172-8c9d-3769a009ddb8)

## Support Assets
If your mission need support assets like helicopters, artillery etc pick one from from the *Custom Compositions*. We will be adding more assets in the future.

## Test Your Mission
Now you can put down enemy forces as per your mission design and test your mission. Things to test are:
* Arsenal content
* Respawn location (yes, kill yourself:)
* Simplex support assets (you need to carry the AN/PRC 77 radio)
* Ability to start Zeus
* Call signs for all squads (slotting screen and go to the map and check the squad number at the top right)

Once you are happy with the mission, you're ready to put the final touches and export it. Check the [next step](https://github.com/Pixelated-Grunt/XDF-Mission-Template/wiki/Fill-in-the-Details).