# What is 'On The Fly'?
On The Fly is a simple, dynamic TvT scenario for Arma Reforger, in which OPFOR has to defend a metal barrel while BLUFOR has to capture it.

![V7O68kb](https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/4f477cb2-fd86-474f-8910-15e90c6cb8c4)

# Gamemode details
* Mod in Arma Reforger Workshop [On The Fly](https://reforger.armaplatform.com/workshop/5EE0938694A39CFB-GRADOnTheFly)
* Supported Maps: Everon
* Supported OPFOR factions: USSR
* Supported BLUFOR factions: US
* Available slots (27 slots each side)
  * 5 squads on each side (Squad Lead, Medic, Automatic Rifleman, Anti-Tank, Rifleman)
  * 1 Commander and his assistant on each side
* Dependencies
  * [Reforger Lobby](https://reforger.armaplatform.com/workshop/5EAF2B0473DB5A99-ReforgerLobby) to allow defining a commander
  * [Shop System](https://reforger.armaplatform.com/workshop/5D2D1436D1FA5A13-ShopSystem) to provide buying weapons, vehicles and fortifications
* Recommended Mods
  * [Coalition Squad Interface](https://reforger.armaplatform.com/workshop/5B0D1E4380971EBD-CoalitionSquadInterface) for better situational awareness

# How to play OTF?

At minimum you need two players to be slotted in, OPFOR commander and BLUFOR commander, because these roles have special abilities and are needed to get the game started.

Both factions spawn near the airfield in the north of everon, marked on the map. Later they will be teleported to their start locations.

The gamemode consists of 4 phases: GAMEMASTER, OPFOR, BLUFOR and GAME. GAMEMASTER, OPFOR and BLUFOR are combined with a countdown from 5 min to 0. This should help to hurry and not to waste any time in preparation. It's not a hard limit and nothing will happen if the time is running down except an alarm sound and the digits becoming red. In the GAME phase there is no countdown but a timer showing the time since the GAME phase started.

## GAMEMASTER phase
This phase has a preparation purpose only. The players can't do anything meaningful to progress the gamemode. An admin needs to enter the Gamemaster Mode to advance to the next phase by pressing the dedicated button.

<img width="412" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/432b96fa-945e-4c24-be8d-5362be41f329">

## OPFOR phase
In this phase the OPFOR commander needs to choose the spawn location for Opfor. He does that by opening the map and creating a non-private custom marker (double-click on the map and choose custom marker on the top) with the text 'opfor' (not case-sensitive). This will immediately teleport all Opfor players to that location.

<img width="426" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/a6aa1389-f955-4718-bd13-d3156c33cefa">

<img width="562" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/893d53bc-7266-46cd-b150-d5023b82764f">

For your own convenience, plase use flat and non-woodland, non-urban spawn locations like fields or streets that are a good amount away from water. That way it's easier to find the barrel which is teleported with you. This also prevents spawning on top of buildings and so on.

The second step for the Opfor commander is to choose the final location of the barrel by picking up, moving and placing the barrel at it's final location. You can pickup the barrel via the provided interaction. The barrel is now part of your inventory. 

<img width="476" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/94ae1689-8540-4bf0-a0a8-0fcad87f615a">

<img width="1036" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/42693226-1d31-4751-84b9-7bc696836c2f">

You can search for a nice spot to defend the barrel and place it there either by drag-and-dropping the barrel out of the inventory (this is not very precise; the barrel spawns near you) or by equipping the barrel like a weapon. This will allow to place the barrel precisely with a blue translucent placement indicator. A left click places the barrel. See Placement Bug for additional information.

<img width="766" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/a2487034-fd97-4d64-a2c5-9599fdbb9a56">

The final step for the commander is to end the OPFOR phase by executing the 'Finish Opfor Phase' interaction (it's a hold action). This starts the BLUFOR phase. From now own the barrel can't be moved anymore.

<img width="476" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/ba68899d-d00b-4a19-96a1-807e7f455453">

The barrel has an additional interaction point to allow accessing a shop for weapons and fortifications. See 'The Shop' for more details. The shop items can be purchased from the start of the OPFOR phase until 5 minutes after the GAME phase started. In the upper right corner you see your current balance. The Opfor commander starts with 5000$ and every other soldier with 200$.

<img width="562" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/dcfe5ac8-0e4a-49a9-91f2-0f5dc9bfa820">

<img width="1061" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/62180f86-9e4a-468a-a693-5f85fc2b03ed">

You can also buy sandbag fortifications. They becoming part of your inventory and can be placed like the barrel. Keep in mind that you can rotate the placing while in previce placing mode with 4 and 6 on numpad.

<img width="676" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/3364c6b3-b204-4cfe-8198-4865ff790305">

Every fortification that is still in the player's inventory 10 minutes after start of the GAME phase will be deleted automatically.

## BLUFOR phase

## GAME phase

## Win Conditions

# The Shop

# Known Issues

## Placement Bug

## Mines

