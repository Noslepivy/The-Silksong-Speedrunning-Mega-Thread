---
title: Downpatching and troubleshooting
description: A video and text guide for downpatching Silksong for Windows, Mac, and Linux, with included manifest ID's and troubleshooting steps 
---
{{< style "text-align:center">}}
A video and text guide for downpatching Silksong for Windows, Mac, and Linux, with included manifest ID's and troubleshooting steps
{{< /style >}}

# Windows Video Guide
This video guide was mainly made for Windows Steam users, but the same premise applies to linux and mac, as you can see in the written guides below.
{{< youtube 0Dywy01mkcY >}}

# Downpatching on Steam
## Windows

1) Open the Steam console -  
Press the Win+R keys to open the run program, then type `steam://nav/console` or `steam://open/console`

2) After opening the console you'll need three things, an app ID, depot ID and manifest ID. The first one is easy, Silksong's app ID is `1030300`. Depot IDs will vary depending on your system: for `Windows - 1030301`  
However manifest ID's will vary depending on both the game version and system version of the game you're downloading.  
A collection of depot and manifest ID's for each game version can be [found below](#download-ids) for convenience.  
Within the steam console you'll need to type : `download_depot appID depotID manifestID`  
- For example if I want to download the Windows release of 1.0.28324 (aka release patch or RP) I would type :
`download_depot 1030300 1030301 3229726349000518284`

3) The version of the game you need will now start to download, once it finishes downloading head to the place it saved to (the steam console will tell you where this is) within your steamapps content folder. By default on windows this is -  
`...\Steam\steamapps\content\app_1030300\depot_1030301`  
**Move this depot folder to somewhere else on your pc.** It doesn't matter too much where, simply put it on your desktop if you like, as long as it is no longer within the Steam file tree, or within your downloads folder, or a OneDrive managed folder. Additionally I recommend renaming this folder so you remember what it is.

4) Add the `steam_appid.txt` file into this folder. You can make this yourself by simply opening a notepad / text document, typing within it - `1030300` (simply just the number, nothing else) **saving it**, then naming this file - `steam_appid` (ending in .txt if you have file name extensions on)
Or, if you like, simply [click this link](https://github.com/hk-speedrunning/Silksong-Resources/releases/download/files/steam_appid.txt), to start downloading a pre-made copy of this file and put it in the folder.

5) Technically your downpatch is now complete, and opening the `Hollow Knight Silksong.exe` should open your downpatched copy of the game. However you may wish to add a shortcut of your game version on steam.
To do this - within your steam library, click "add a non-steam game" and navigate to where you put your newly downloaded game version (selecting `Hollow Knight Silksong.exe`). Again, I'd recommend naming this new steam launch within the properties, just so you remember which version it is.

## Mac

1) Open the Steam console -  
Typing `steam://nav/console` into your browser search bar  
Or, navigating to the terminal (Cmd+Space, then searching for Terminal) and typing `/Applications/Steam.app/Contents/MacOS/steam_osx -console`

2) After opening the console you'll need three things, an app ID, depot ID and manifest ID. The first one is easy, Silksong's app ID is `1030300`. Depot IDs will vary depending on your system: for `Mac - 1030302`  
However manifest ID's will vary depending on both the game version and system version of the game you're downloading.  
A collection of depot and manifest ID's for each game version can be [found below](#download-ids) for convenience.  
Within the steam console you'll need to type : `download_depot appID depotID manifestID`
- For example if I want to download the Mac release of 1.0.28324 (aka release patch or RP) I would type :
`download_depot 1030300 1030302 1365730835793684614`

3) The version of the game you need will now start to download, once it finishes downloading head to the place it saved to (the steam console will tell you where this is) within your steamapps content folder. By default on Mac this is -  
`~/Library/Application Support/Steam/Steam.AppBundle/Steam/Contents/MacOS/steamapps/content/app_1030300/depot_1030302`  
**Move this depot folder to somewhere else on your pc.** It doesn't matter where, simply put it on your desktop if you like, as long as it is no longer within the Steam file tree. Additionally I recommend renaming this folder so you remember what it is.

4) Add the `steam_appid.txt` file into this folder. You can make this yourself by simply opening a notepad / text document, typing within it - `1030300` (simply just the number, nothing else) **saving it**, then naming this file - `steam_appid` (ending in .txt if you have file name extensions on)
Or, if you like, simply [click this link](https://github.com/hk-speedrunning/Silksong-Resources/releases/download/files/steam_appid.txt), to start downloading a pre-made copy of this file and put it in the folder.

5) Technically your downpatch is now complete, and opening the `Hollow Knight Silksong.app` should open your downpatched copy of the game. However you may wish to add a shortcut of your game version on steam.
To do this - within your steam library, click "add a non-steam game" and navigate to where you put your newly downloaded game version (selecting `Hollow Knight Silksong.app`). Again, I'd recommend naming this new steam launch within the properties, just so you remember which version it is.

## Linux

1) Open the Steam console -  
Navigate to the terminal (typically Ctrl+Alt+T) and type steam `steam://open/console` or `steam steam://nav/console`  
Alternatively you can try `steam -console` or `steam -dev`

2) After opening the console you'll need three things, an app ID, depot ID and manifest ID. The first one is easy, Silksong's app ID is `1030300`. Depot IDs will vary depending on your system: for `Linux - 1030303`  
However manifest ID's will vary depending on both the game version and system version of the game you're downloading.  
A collection of depot and manifest ID's for each game version can be [found below](#download-ids) for convenience.  
Within the steam console you'll need to type : `download_depot appID depotID manifestID`
- For example if I want to download the Linux release of 1.0.28324 (aka release patch or RP) I would type :
`download_depot 1030300 1030303 8384590172287463475`

3) The version of the game you need will now start to download, once it finishes downloading head to the place it saved to (the steam console will tell you where this is) within your steamapps content folder. 
`~/.local/share/Steam/steamrt64/steamapps/content/app_1030300/depot_1030303`  
**Move this depot folder to somewhere else on your pc.** It doesn't matter where, simply put it on your desktop if you like, as long as it is no longer within the Steam file tree. Additionally I recommend renaming this folder so you remember what it is.

4) Add the `steam_appid.txt` file into this folder. You can make this yourself by simply opening a notepad / text document, typing within it - `1030300` (simply just the number, nothing else) **saving it**, then naming this file - `steam_appid` (ending in .txt if you have file name extensions on)
Or, if you like, simply [click this link](https://github.com/hk-speedrunning/Silksong-Resources/releases/download/files/steam_appid.txt), to start downloading a pre-made copy of this file and put it in the folder.

5) Technically your downpatch is now complete, and opening `Hollow Knight Silksong` should open your downpatched copy of the game. However you may wish to add a shortcut of your game version on steam.
To do this - within your steam library, click "add a non-steam game" and navigate to where you put your newly downloaded game version (selecting `Hollow Knight Silksong`). Again, I'd recommend naming this new steam launch within the properties, just so you remember which version it is.


# Downpatching on GOG
Within the GoG galaxy client, navigate to your game > enter the customisation menu > Manage installation > Configure > Uncheck "Auto-Updates" > You can now select from a list which version of the game you want to play.

Note that not all versions are available on GoG.

![GoG Downpatching Gif](https://support.gog.com/hc/article_attachments/21084276988061)

# Download ID's
## Main Patches
The provided download ID's below are patches legal to use on the leaderboard, **beta patches are not allowed for the leaderboards.**
### 1.0.28324 AKA Release Patch (RP).
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#1.0.28324)  
[Team Cherry Blog Post](https://www.teamcherry.com.au/blog/silksong-available-now) | [Steam Community Post](https://store.steampowered.com/news/app/1030300/view/502835327731238565)
- Windows: `download_depot 1030300 1030301 3229726349000518284`
- MacOS: `download_depot 1030300 1030302 1365730835793684614`
- Linux: `download_depot 1030300 1030303 8384590172287463475`

### 1.0.28497
AKA "Patch 1" - Or "497"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Patch_1)  
[Team Cherry Blog Post](https://www.teamcherry.com.au/blog/silksong-patch-1) | [Steam Community Post](https://store.steampowered.com/news/app/1030300/view/497206645180334094)
- Windows: `download_depot 1030300 1030301 539129767115354441`
- MacOS: `download_depot 1030300 1030302 8670159430480702509`
- Linux: `download_depot 1030300 1030303 6701825740120558137`

### 1.0.28561
AKA "561"   
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#1.0.28561)  
- Windows: `download_depot 1030300 1030301 8642535143474926050`
- MacOS: `download_depot 1030300 1030302 9022715293716759452`
- Linux: `download_depot 1030300 1030303 6373658714389144408`

### 1.0.28650 
AKA "Patch 2" - Or "650"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Patch_2)
[Team Cherry Blog Post](https://www.teamcherry.com.au/blog/silksong-patch-2) | [Steam Community Post](https://store.steampowered.com/news/app/1030300/view/503962497384974197)
- Windows: `download_depot 1030300 1030301 3900764848237536293`
- MacOS: `download_depot 1030300 1030302 7832939953657548180`
- Linux: `download_depot 1030300 1030303 7495630131038458486`

### 1.0.28714
AKA "714"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#1.0.28714)  
- Windows: `download_depot 1030300 1030301 5977483240701257214`
- MacOS: `download_depot 1030300 1030302 7917356342743942630`
- Linux: `download_depot 1030300 1030303 1617544312110692774`

This patch has 2 versions, the ones above have a newer Unity version which makes some glitches harder (what we call "Bad 714"). The below have the old Unity version ("Good 714"):
- Windows: `download_depot 1030300 1030301 6773297648406051922`
- MacOS: `download_depot 1030300 1030302 7562703448257682540`
- Linux: same as above

### 1.0.28891 
AKA "Patch 3" - Or "891"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Patch_3)  
[Team Cherry Blog Post](https://www.teamcherry.com.au/blog/silksong-patch-3) | [Steam Community Post](https://store.steampowered.com/news/app/1030300/view/503964399479816737)
- Windows: `download_depot 1030300 1030301 3690203822520536668`
- MacOS: `download_depot 1030300 1030302 2374057204384257562`
- Linux: `download_depot 1030300 1030303 5954103139200615141`

### 1.0.29242 
AKA "Patch 4" - Or "242"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Patch_4)  
[Team Cherry Blog Post](https://www.teamcherry.com.au/blog/silksong-patch-4) | [Steam Community Post](https://store.steampowered.com/news/app/1030300/view/595164831678464450)
- Windows: `download_depot 1030300 1030301 426651197780377263`
- MacOS: `download_depot 1030300 1030302 2058007571598677908`
- Linux: `download_depot 1030300 1030303 8078874762924599313`

### 1.0.29315
AKA "315"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Patch_4)  
[Steam Community Post](https://steamcommunity.com/app/1030300/discussions/0/670600486987142014/)
- Windows: `download_depot 1030300 1030301 3545882420322545098`
- MacOS: `download_depot 1030300 1030302 7345001466169537628`
- Linux: `download_depot 1030300 1030303 4349246050376532986`

### 1.0.29909
AKA "909"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Patch_5)  
- Windows: `download_depot 1030300 1030301 3853982342899707391`
- MacOS: `download_depot 1030300 1030302 8626896570586771768`
- Linux: `download_depot 1030300 1030303 2218100490558811317`

### 1.0.29926
AKA "926"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Patch_5)  
- Windows: `download_depot 1030300 1030301 3703686001292550981`
- MacOS: `download_depot 1030300 1030302 4837712425280970616`
- Linux: `download_depot 1030300 1030303 6891565886978421564`

### 1.0.29980
AKA "980"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Patch_5)  
- Windows: `download_depot 1030300 1030301 468692862190470536`
- MacOS: `download_depot 1030300 1030302 4899622998101152532`
- Linux: `download_depot 1030300 1030303 7780372375671997910`

### 1.0.30000 
AKA "Patch 5" - Or "30k"  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Patch_5)  
[Team Cherry Blog Post](https://www.teamcherry.com.au/blog/silksong-patch-5) | [Steam Community Post](https://store.steampowered.com/news/app/1030300/view/528748148995130140)
- Windows: `download_depot 1030300 1030301 4421626056705534276`
- MacOS: `download_depot 1030300 1030302 4136280015582261500`
- Linux: `download_depot 1030300 1030303 7921642076658611197`

### 1.1.33339
**Note that this patch is banned in fishing categories, due to the pity save-file cary-over bug.**  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Sea_of_Sorrow)  
[Team Cherry Blog Post](https://www.teamcherry.com.au/blog/sos-release) | [Team Cherry Patch Notes](https://www.teamcherry.com.au/blog/sos-patch1) | [Steam Community Post](https://store.steampowered.com/news/app/1030300/view/687524138834723321)
- Windows: `download_depot 1030300 1030301 2689580834018581904`
- MacOS: `download_depot 1030300 1030302 4451388734196514223`
- Linux: `download_depot 1030300 1030303 2072692337956276794`

### 1.1.33404
AKA Sea of Sorrow Patch 1  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Sea_of_Sorrow_Patch_1)  
[Team Cherry Patch Notes](https://www.teamcherry.com.au/blog/sos-patch1) | [Steam Community Post](https://store.steampowered.com/news/app/1030300/view/679643473055319888)
- Windows: `download_depot 1030300 1030301 4033735316305741010`
- MacOS: `download_depot 1030300 1030302 3003384247926749078`
- Linux: `download_depot 1030300 1030303 1575374219702122671`

### 1.1.33502
AKA Sea of Sorrow Patch 2  
AKA Latest Patch. This is the current live version on Steam.  
[Wiki Patch Notes](https://hollowknight.wiki/w/Updates_(Silksong)#Sea_of_Sorrow_Patch_2)  
[Steam Community Post](https://store.steampowered.com/news/app/1030300/view/272068436871350200)  
- Windows: `download_depot 1030300 1030301 1359519868171304170`
- MacOS: `download_depot 1030300 1030302 6133603545046904024`
- Linux: `download_depot 1030300 1030303 6884175362890901587`

# Troubleshooting
Steps you can take if downpatching isn't working for you one way or another.
## The Basics
**If a depot isn't downloading from Steam -**
- Double, and triple check the download ID's you are using are correct 
- Check your network connection, and reset it if necessary
- Restart Steam
- Restart your PC
- Try again later, as Steam may be temporarily down

**If it isn't launching the correct patch -**
- Check you have correctly added the `steam_appid.txt` file to your folder, from Step 4 of the above guides
- Ensure you have removed the depot folder from the Steam file tree (i.e. making sure it is no longer in `...steam\steamapps\...`) as mentioned in step 3
- Ensure the depot is not inside a OneDrive managed folder as mentioned in step 3 for Windows users
- Check you used the correct ID's for downloading 

**If the game exe / app / file is running correctly, but the steam launch you created is not**
- Double check the launch path you added through steam is correct, or simply remove it, and try step 5 of the above guide again
- For those on Linux, double check for any launch arguments you may need to add when running the game for your distro, and for any 

**If you find other weird behavior** - try a reinstall of the game version, or see the below [Deleting your registry file](#deleting-your-registry-file)

## Deleting your registry file
Some people have issues with their game after downpatching from a later patch to an older patch. These might include the game crashing, not accepting inputs, performance issues, or a permanent black screen on launch. If you have weird issues like this, deleting Silksong's folder in your Registry might help.

Note this will revert any changes made to the settings, including but not limited to, any rebound controls, audio, video, and language settings. Additionally it may remove the option to use steel soul mode, however this can be easily re-obtained using a code (Up, Up, Down, Down, Left, Right, Left, Right - using the directional keys, or dpad on controller) in the extras menu.

**For windows** :
1) Press the Win+R keys together to open the run panel
2) Type in regedit and hit enter.
3) When reg edit is open navigate to Computer\HKEY_CURRENT_USER\Software\Team Cherry\Hollow Knight Silksong
4) Delete the "Hollow Knight Silksong" folder (a confirmation window should popup asking if you want to delete this key and all its sub-keys, select yes).

**For Linux the equivalent is deleting this file :**  
(Note - if you're using proton, Protontricks would be needed to regedit like windows)  
`~/.config/unity3d/Team Cherry/Hollow Knight Silksong/pref`

**For Mac the equivalent is deleting this file :**  
`$HOME/Library/Preferences/unity.Team Cherry.Hollow Knight Silksong.plist`
