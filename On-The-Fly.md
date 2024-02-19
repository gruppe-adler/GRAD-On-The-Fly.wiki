# What is 'On The Fly'?

On The Fly is a simple, dynamic TvT scenario for Arma Reforger, in which OPFOR has to defend a metal barrel while BLUFOR has to capture it.

![V7O68kb](https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/4f477cb2-fd86-474f-8910-15e90c6cb8c4)

<img width="1018" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/f72286f4-9ae0-40ea-9bfb-a313550f83a1">

<img width="1024" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/57959593-82b8-4af3-ab53-a802a40a125d">

# Gamemode details

* Mod in Arma Reforger Workshop [On The Fly](https://reforger.armaplatform.com/workshop/5EE0938694A39CFB-GRADOnTheFly)
* Supported Maps: Everon
* Supported OPFOR factions: USSR
* Supported BLUFOR factions: US
* Join in progress: not possible due to the spectator of the Reforger Lobby mod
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

<img width="1082" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/c43adc5a-075b-4140-9fda-359add3b85a7">

Both factions spawn near the airfield in the north of everon, marked on the map. Later they will be teleported to their start locations.

<img width="403" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/7b95da1a-60ca-4682-b086-04c67dccb027">

The gamemode consists of 4 phases: GAMEMASTER, OPFOR, BLUFOR and GAME. GAMEMASTER, OPFOR and BLUFOR are combined with a countdown from 5 min to 0. This should help to hurry and not to waste any time in preparation. It's not a hard limit and nothing will happen if the time is running down except an alarm sound and the digits becoming red. In the GAME phase there is no countdown but a timer showing the time since the GAME phase started.

## GAMEMASTER phase

This phase has a preparation purpose only. The players can't do anything meaningful to progress the gamemode. An admin needs to enter the Gamemaster Mode to advance to the next phase by pressing the dedicated button.

<img width="412" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/432b96fa-945e-4c24-be8d-5362be41f329">

## OPFOR phase

In this phase the OPFOR commander needs to choose the spawn location for Opfor. He does that by opening the map and creating a non-private custom marker (double-click on the map and choose custom marker on the top) with the text 'opfor' (not case-sensitive). This will immediately teleport all Opfor players to that location.

<img width="426" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/a6aa1389-f955-4718-bd13-d3156c33cefa">

<img width="562" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/893d53bc-7266-46cd-b150-d5023b82764f">

For your own convenience, please use flat and non-woodland, non-urban spawn locations like fields or streets that are a good amount away from water. That way it's easier to find the barrel which is teleported with you. This also prevents spawning on top of buildings and so on.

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

You can also buy sandbag fortifications. They are becoming part of your inventory and can be placed like the barrel. Keep in mind that you can rotate the placing while in precise placing mode with 4 and 6 on numpad.

<img width="676" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/3364c6b3-b204-4cfe-8198-4865ff790305">

Every fortification that is still in the player's inventory 10 minutes after start of the GAME phase will be deleted automatically.

Once placed fortifications are still pickupable for a certain amount of time.

## BLUFOR phase

In this phase it's the Blufor commanders turn for preparation. On the map every player can now see a red flag indicating the position of the barrel and a red circle indicating the 1 km spawn prevention zone. Now the Blufor commander needs to chose the Blufor spawn location like the Opfor commander did by creating a custom map marker with the text 'blufor' (not case-sensitive). This will immediately teleport all Blufor players to that location around a flag with a traffic cone. See also teleport hints under 'OPFOR phase'. With the teleport done the GAME phase starts immediately.

<img width="455" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/97294af0-3751-4b02-8ac7-899e13d17384">

<img width="633" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/361f8c4b-6f71-489f-8784-600a055dfbc0">

The flag is not moveable. It contains a shop interaction like the Opfor barrel for purchasing weapons, ammunition and vehicles. See 'The Shop' for more details.

<img width="609" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/6fea30b7-cf47-4b47-ae7c-5508ca1f6683">

<img width="959" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/0bcbbb6f-989a-4e65-9786-857be86102ba">

If you decide to buy a vehicle then this vehicle will spawn at the location of the traffic cone. Therefore it's a good practice to relocate the traffic cone (like the barrel or the fortifications) before spawning any vehicles. Look for an open space far away from trees and buildings on a mostly flat surface (no steep terrain).

<img width="503" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/420cddf3-631f-451c-b2e2-627ea69937b2">

<img width="622" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/2bd5c085-e458-486d-82ec-fe49b6a70c1c">

<img width="762" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/174021ca-9feb-4a5e-8572-0d5e1ad2c0ed">

## GAME phase

Now it's up to Opfor to defend the barrel. Blufor needs to conquer the barrel. The phase runs until one of the winning conditions is met. On the upper corner you see a timer showing the time since the GAME phase started. It's also visible in the spectator, on the map or in inventory.

## Win Conditions

There are two win conditions for Blufor, eleminating Opfor or conquering the barrel. Conquering the barrel is done by activating the smoke at the barrel. The smoke is smoking for 120 seconds while changing it's color from green to red. If the time is running up then Blufor wins, even if there are still Opfor players alive.

The smoke can be disabled by Opfor any time which resets the counter.

Opfor has only one win condition, eliminate all Blufor players while defending the barrel.
 
<img width="956" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/4d57f275-1013-4fbb-b2dd-a0a68da760d5">

<img width="652" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/cba317a3-db8c-4840-a343-0571e42426b2">

<img width="584" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/02f246fa-4d61-4dec-b297-32694adacc8e">

<img width="554" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/9079c3b9-35fc-4ab7-b1b5-61463970c39c">

<img width="479" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/2419a959-7093-4c77-8e22-33c7fbc19edb">

# The Shop

The shop is available for all Blufor (Flag) and Opfor (Barrel) players. Both commanders have 5000$ and all other soldiers have 200$ in their wallet (see inventory). That means that only commanders can buy vehicles, large fortifications and weapons. Players can buy smoke, grenades and ammunition. But the commander can decide to buy weapons for his teammates.

The shops are only available for a certain amount of time, see the phases. Bought fortifications will be deleted from inventory if not placed after a certain period, see the phases.

It's a good idea to buy backpacks. This will increase the amount of items that a player can carry.

## Opfor Shop

### Rifles

<img width="1053" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/d078345d-26aa-409c-9497-aaaa58a4b058">

### Machine Guns

<img width="1058" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/26415c34-dc02-4a39-a8ae-d4ab926913e5">

### Magazines

<img width="1056" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/018ef88b-791f-45eb-bf01-7834fb1ad967">

### Explosives

<img width="1058" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/9a19a30f-8411-4c45-bd40-1134a38724ba">

### Grenades

<img width="1058" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/06dadc96-710e-423c-81e3-b22cdd7cc889">

### Launchers

<img width="1058" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/830843ab-674c-40e8-813b-8fa3df1cff75">

### Rockets

<img width="1056" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/85763113-7a71-4d2f-90fd-ac1d2ff89941">

### Backpacks

<img width="1053" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/7f758386-1be2-4128-8fb2-aada39c24fb0">

### Fortifications

<img width="1055" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/6a7507b1-33b3-4252-b793-9580b1c90b70">

## Blufor Shop

### Rifles

<img width="988" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/8be140e8-be0a-4c48-a193-58e2db82ba89">

### Machine Guns

<img width="986" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/360c080d-f205-441d-8a62-215a11e02bd6">

### Magazines

<img width="985" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/929e41c3-0fb8-4a3a-8ba2-673c18fadd5f">

### Grenades

<img width="980" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/51212380-4d6f-4795-86d6-4ceade71e87c">

### Launchers

<img width="973" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/b98f3f9f-b622-49ab-a205-f9016a19782b">

### Rockets

<img width="977" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/9f634011-2dce-4376-87d8-5ac05c07dd29">

### Backpacks

<img width="981" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/5ef0524f-b0cb-4650-ab38-87a2df018c30">

### Helicopters

<img width="970" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/830f103d-7abe-4864-b551-90e04d497a2d">

### Wheeled

<img width="970" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/6ef15e49-7cc4-4036-9266-82f735a2d480">

# Known Issues

This Gamemode for Arma Reforger is still under development. Expect to experience unintended gameplay or bugs. Please give us feedback at any time and provide useful information like screenshots, logs and steps to reproduce. This will allow us to fix these issues as soon as possible. Feel free to create an GutHub issue.

## Placement Bug

Probably because of a bug within vanilla Arma Reforger the objects like the barrel, the fortifications or the traffic cone have no collision after they where placed with the precision placement method (blue translucent preview). The fortifications will still block bullets but you can run through them. This is already reported to BI. If you want to prevent that and precision is not that necessary then use drag-and-drop from the inventory. In that case the placed objects will have collision.

## Teleport Problems

It's possible that not all players will be teleported automatically. In that case the Gamemaster needs to teleport them manually. Please write an issue if that happend to you.

## Map Marker Problems

If some map markers does not show up like the red flag and the red circle after the OPFOR phase then please write an issue.

## Mines

The mines that Opfor can buy in it's shop are anti-vehicle mines. Running on them is possible. But you can let them explode if you shoot them. Then it's like a remote explosive. You only need line of sight.

## Spectator 

As part of the Lobby Mod there is a Spectator which you will automatically enter. We think it's self-explanatory. With a push-to-talk hotkey like in the Lobby itself you can talk to others.

<img width="956" alt="image" src="https://github.com/gruppe-adler/GRAD-On-The-Fly/assets/50139270/a66d789f-9df5-4a3e-a88f-ce26856d1f21">
