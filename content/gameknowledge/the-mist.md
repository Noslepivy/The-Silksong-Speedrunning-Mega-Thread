---
title: The Mist
description: Information on navigating Silksong's Mist for speedrunners.
lightgallery: true
lightgallerythumbnails: true
---
>[!NOTE]
> The Mist was reworked on patch 1.0.29242, this resulted in some tech like room juggling no longer working. You can still *somewhat* take advantage of juggling, such as juggling while at 8 rooms completed, so you can go down to a score of 7 and still exit to the right (or left if entering from Bilewater) as the final exit, to avoid an infinite loop of rooms.

# The TLDR
As a shorthand for how to traverse the mist -  
- In the first two rooms, use Needolin to find the correct exit.
- In the third room, take any left or right exit except where you came from. 
  - On patches 1.0.29242+, if there are more than one of these, use Needolin to find the correct one.
- The fourth room is just going straight as an intermission / "Halfway point".
- In the fifth room, use Needolin to find the correct exit.
- In the sixth room, take the rightwards* exit if only one exists, or use the Needolin to find the correct rightwards exit if there are multiple. (*Or leftward if coming from Bilewater.)

On patches below 1.0.29242, at any point you can choose to "juggle" a room, where you will go back a room purposefully, to take a faster exit.

# Video By OxBox On the Mist's mechanics
{{< youtube XnCsbhWmSQE >}}

# Labeled Maps and spawning mechanics
## Wraith Spawns
{{< image-gallery >}}
{{< image src="/media/screenshots/mist-maps/wraith-spawns/m1-wraiths.png" caption="M1 Wraith spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/wraith-spawns/m2-wraiths.png" caption="M2 Wraith spawns" width="170" >}}
{{< image src="/media/screenshots/mist-maps/wraith-spawns/m3-wraiths.png" caption="M3 Wraith spawns" width="60" >}}
{{< image src="/media/screenshots/mist-maps/wraith-spawns/m4-wraiths.png" caption="M4 Wraith spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/wraith-spawns/m5-wraiths.png" caption="M5 Wraith spawns" width="150" >}}
{{< image src="/media/screenshots/mist-maps/wraith-spawns/m6-wraiths.png" caption="M6 Wraith spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/wraith-spawns/m7-wraiths.png" caption="M7 Wraith spawns" width="80" >}}
{{< image src="/media/screenshots/mist-maps/wraith-spawns/m8-wraiths.png" caption="M8 Wraith spawns" width="120" >}}
{{< /image-gallery >}}
The primary hazard in the maze are hostile wraiths, which begin spawning in the second room. The number of wraiths per room increases as the player progresses, starting with up to 2 wraiths in the second room, 3 in the third, up to 4 in the first room past the crossing, and up to 5 from there onwards. The total number in later rooms depends on the size of the room itself (smaller rooms max out at 3 wraiths). Wraiths begin spawning even if the player takes an incorrect exit in the first room of the maze, and once they begin spawning they correlate to the player’s score. If the player fails the final room, for example, no more than 2 wraiths will spawn on the reset. Additionally, rooms with less spawn points than the current spawn amount can only spawn as many wraiths as the spawn points allow - For example, if you have completed 5 rooms up-to 5 wraiths are expected to spawn, but with M7 only having 3 spawn points, only 3 wraiths will spawn (populating all 3 spaces).

## Moth Spawns
{{< image-gallery >}}
{{< image src="/media/screenshots/mist-maps/moth-maps/m1-moths.png" caption="M1 Moth spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/moth-maps/m2-moths.png" caption="M2 Moth spawns" width="170" >}}
{{< image src="/media/screenshots/mist-maps/moth-maps/m3-moths.png" caption="M3 Moth spawns" width="60" >}}
{{< image src="/media/screenshots/mist-maps/moth-maps/m4-moths.png" caption="M4 Moth spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/moth-maps/m5-moths.png" caption="M5 Moth spawns" width="150" >}}
{{< image src="/media/screenshots/mist-maps/moth-maps/m6-moths.png" caption="M6 Moth spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/moth-maps/m7-moths.png" caption="M7 Moth spawns" width="80" >}}
{{< image src="/media/screenshots/mist-maps/moth-maps/m8-moths.png" caption="M8 Moth spawns" width="120" >}}
{{< /image-gallery >}}
The lightmoths which the player must use to identify room solutions spawn randomly across a set of predetermined spawn points per room. This results in a large number of possible spawn set permutations in each room, though some rooms seem to have more variance than others due to a difference in number of possible spawn points versus how many moths are actually spawned (M4 is the notable outlier in having high variance).
- M1 will populate 2 out of the 3 possible spawns (2/3)
- M2 will populate 3 out of the 5 possible spawns (3/5)
- M3 2/4
- M4 3/7
- M5 4/7
- M6 2/4
- M7 2/4
- M8 3/4

## Wraith and moth spawns together
{{< image-gallery >}}
{{< image src="/media/screenshots/mist-maps/combined-maps/m1-combined.png" caption="M1 Moth + Wraith spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/combined-maps/m2-combined.png" caption="M2 Moth + Wraith spawns" width="170" >}}
{{< image src="/media/screenshots/mist-maps/combined-maps/m3-combined.png" caption="M3 Moth + Wraith spawns" width="60" >}}
{{< image src="/media/screenshots/mist-maps/combined-maps/m4-combined.png" caption="M4 Moth + Wraith spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/combined-maps/m5-combined.png" caption="M5 Moth + Wraith spawns" width="150" >}}
{{< image src="/media/screenshots/mist-maps/combined-maps/m6-combined.png" caption="M6 Moth + Wraith spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/combined-maps/m7-combined.png" caption="M7 Moth + Wraith spawns" width="80" >}}
{{< image src="/media/screenshots/mist-maps/combined-maps/m8-combined.png" caption="M8 Moth + Wraith spawns" width="120" >}}
{{< /image-gallery >}}

## Trap Spawns
{{< image-gallery >}}
{{< image src="/media/screenshots/mist-maps/trap-spawns/m1-traps.png" caption="M1 trap spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/trap-spawns/m2-traps.png" caption="M2 trap spawns" width="170" >}}
{{< image src="/media/screenshots/mist-maps/trap-spawns/m3-traps.png" caption="M3 trap spawns" width="60" >}}
{{< image src="/media/screenshots/mist-maps/trap-spawns/m4-traps.png" caption="M4 trap spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/trap-spawns/m5-traps.png" caption="M5 trap spawns" width="150" >}}
{{< image src="/media/screenshots/mist-maps/trap-spawns/m6-traps.png" caption="M6 trap spawns" width="200" >}}
{{< image src="/media/screenshots/mist-maps/trap-spawns/m7-traps.png" caption="M7 trap spawns" width="80" >}}
{{< image src="/media/screenshots/mist-maps/trap-spawns/m8-traps.png" caption="M8 trap spawns" width="120" >}}
{{< /image-gallery >}}
All traps are part of a set, the number of trap sets that spawn is determined by the number of trap sets available for that scene multiplied by the mist level multiplier (0.25/0.25/0.35/0.5/0.7)(this value is always rounded up). A trap is then randomly selected from each chosen set and spawned in. The traps denoted by numbers are part of trap sets, the ones denoted by letters are not part of trap sets and are always spawned, again picking randomly from the available options. The squares in the top left are non-trapped platforms or non-existent objects.

## Room hitboxes only
{{< image-gallery >}}
{{< image src="/media/screenshots/mist-maps/collider-maps/m1-colliders.png" caption="M1 Hitboxes" width="200" >}}
{{< image src="/media/screenshots/mist-maps/collider-maps/m2-colliders.png" caption="M2 Hitboxes" width="170" >}}
{{< image src="/media/screenshots/mist-maps/collider-maps/m3-colliders.png" caption="M3 Hitboxes" width="60" >}}
{{< image src="/media/screenshots/mist-maps/collider-maps/m4-colliders.png" caption="M4 Hitboxes" width="200" >}}
{{< image src="/media/screenshots/mist-maps/collider-maps/m5-colliders.png" caption="M5 Hitboxes" width="150" >}}
{{< image src="/media/screenshots/mist-maps/collider-maps/m6-colliders.png" caption="M6 Hitboxes" width="200" >}}
{{< image src="/media/screenshots/mist-maps/collider-maps/m7-colliders.png" caption="M7 Hitboxes" width="80" >}}
{{< image src="/media/screenshots/mist-maps/collider-maps/m8-colliders.png" caption="M8 Hitboxes" width="120" >}}
{{< /image-gallery >}}

# Additional resources
## [The Mist Document](<https://docs.google.com/document/d/1wGYxE_mDfZ_Qtbs6cvcTZggTFPYTBJ9Rijno0VZkNdA/>)
A detailed doc with additional info to help understand the mists underlying mechanics. [Click here, or the title to visit it.](https://docs.google.com/document/d/1wGYxE_mDfZ_Qtbs6cvcTZggTFPYTBJ9Rijno0VZkNdA/)
## [Mist Strats Thread](https://discord.com/channels/772964112908156938/1526659889512976506)
Additionally you may want to visit, the [Mist Strats Thread](https://discord.com/channels/772964112908156938/1526659889512976506). A discussion thread for the best Mist strategies, and movement (mainly for Any%) within the speedrunning discord.
## [Blooklet Room Quiz](https://dashboard.blooket.com/set/68c6181c1e8053292cd5867e) (Easy)
A Blooklet quiz, made by TaigaSP to help learning, quickly identifying, mist rooms at a glance.
## [Vercel Room Quiz](https://mistguessr.vercel.app/) (Hard)
A Vercel app quiz made by Zoph to correctly identify mist entrances, and how many exits a room has, testing you slightly harder than the above quiz. 
## [Anki Deck Notes](https://discord.com/channels/772964112908156938/1365521442741026900/1419118006600204418)
An Anki deck (similar to "flash cards") for quickly learning details about each room, testing your knowledge. (This link is a resource within the Speedrunning Discord, be sure to join first to get access!)