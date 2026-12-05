# Port Calder

A chunky, sun-soaked open-world toy city on a bay, playable in the browser. Jack any car or boat, shoot it out with the cops, switch sides and run your own police squad, or break into Fort Calder, the army base south of the city, and steal a tank, an attack helicopter or a fighter jet. Rockets, tank shells and hard crashes punch holes in buildings until they come down, and blasts crater the roads.

**Play it:** https://gusnarang.github.io/port-calder/

## Controls

| Key | Action |
| --- | --- |
| WASD | Walk, drive or fly · Shift to sprint |
| Mouse | Aim · left click shoots · hold right click to steady your aim |
| R · G | Reload · throw a grenade at the cursor |
| Space | Dodge roll · handbrake drift · climb in a helicopter or jet (Shift descends) |
| E | Get in, jack a car or boat, steal army vehicles, get out, open the gun shop |
| 1–5 | Fists, pistol, SMG, shotgun, rifle · mouse wheel cycles |
| I | Arsenal mode: every gun, endless ammo and grenades |
| M · H · N · Esc | City map · horn · mute · pause |
| T | Change radio station in a vehicle · turn the soundtrack on or off on foot |
| O | Police mode: take over a nearby officer, or badge in from a cop car or Precinct 9 · O again goes off duty |
| B · Z · X · C | On duty: call backup · send the squad to the cursor · regroup on you · plan a raid at the cursor |

In tanks, armoured trucks, gunships and jets, left click fires the gun and right click fires the heavy weapon.

Fighter jets: hold W to throttle up. The jet lifts off at about 140 km/h, then its nose follows the mouse (A and D bank harder). Space climbs, Shift dives, S throttles back. Near the edge of the map the jet banks back toward the city by itself.

At four stars a police chopper joins the chase. Put your crosshair on it to lock on: every weapon then aims at it, and rockets and shells home in. Shoot it down and the next one takes about 35 seconds to arrive.

Hold five stars for 30 seconds and the army is deployed. Tanks, armoured trucks and jeeps hunt you on the roads, soldiers jump out when you are on foot, a gunship circles overhead firing its chain gun and rockets, and fighter jets fly bombing runs across your position every 20 seconds or so. The HUD counts down before they arrive. Lock on to the gunship and jets to shoot them down. The army stands down once you drop below four stars.

Toro V12 supercars are low wedge-shaped cars with scissor doors, and the fastest cars in the city. You start on the sidewalk next to a green one with its doors up. More turn up in traffic, in parking spots and outside the Vance Island mansion. The doors drop shut when you drive off and swing back up when you get out.

Getting in a car, you walk to the door, open it and climb in. If someone is driving, you yank them out onto the road first. Getting out opens the door and you step out beside it.

Radio: every car has a radio tuned to one of five stations (Calder FM, Riptide 98.4, Harbour Lo-Fi, Redline Rock and Sunset Disco), and the station name and song pop up at the top of the screen. Press T to change station or switch it off. The music is original and composed in the browser as it plays. On foot a soundtrack plays instead, and it picks up when you are wanted.

Parachute: bail out of a helicopter or jet more than about 6 m up and a parachute opens. WASD steers, Shift spills air to drop faster, and Space opens it early.

## Police mode

Press O near a police officer to take over their body. Your old self wanders off as a civilian, and any officers nearby join your squad. You can also press O sitting in a police car or standing outside Precinct 9. You need zero stars to put on the badge.

On duty:

- **Squad.** B calls a patrol car with two officers (SWAT vans turn up for raids). Officers follow you on foot, climb back into their cars or ride along with you when you drive, and shoot at any armed suspect or hostile gang member they can see. Z sends everyone to the spot under the cursor, X calls them back to you. On the map (M), left click dispatches the squad anywhere in the city.
- **Raids.** C, or right click on the map, plans a raid. Pick any city block and a crew of armed suspects, including a tougher boss, holes up there. The purple D icons on the map are known hideouts that pay more. Raid the Riptide Crew yard or the Vance Island mansion and you have to take down ten of them while they keep sending reinforcements. A finished gang raid keeps the turf quiet for four minutes. Your squad rolls to the target with sirens on and holds there until you arrive, or follows you in if you press X.
- **Crime calls.** Dispatch sends you to armed robberies, drug deals, muggings and stolen cars, marked with an orange beacon. Muggers run when they see you, so catch them on foot. Stolen cars flee, and the suspects bail out once the car is shot up.
- **Arrests.** Hurt suspects and gang members often give up and put their hands in the air. Press E next to them to cuff them for a bonus, or let your squad do it. Cleared calls, raids and arrests earn promotions from Rookie up to Captain, and each rank lets you run more units.
- **Siren.** H toggles the siren in a police car, and traffic pulls over for you.
- **Internal Affairs.** Your bullets pass through your own squad, but killing an officer or a suspect who surrendered earns a strike. Three strikes and your badge is revoked with three stars on your head. Killing a civilian docks $250 from your pay.

Boats: W throttles, S reverses, A and D steer. Press E near a jetty or the shore to hop out; anywhere else you swim ashore. Police boats come after you on the water when you are wanted.

## Places to go

- **Downtown and the neighbourhoods.** The city follows the coastline instead of a square grid, with taller towers in the centre.
- **Fort Calder.** The army base, with tanks, armoured trucks, gunships and three fighter jets on the air strip. Soldiers open fire on trespassers.
- **Calder Marina.** Wooden jetties on the bay with a speedboat, a dinghy, a yacht and a police boat tied up. More boats sit at the docks and off Vance Island, and a stash floats on a buoy out in the bay.
- **Calder Hills.** A headland of rolling hills west of the bay, with the CALDER letters on the slope and a dirt trail up to a lookout with a radio mast. Drive the trail to the summit for a stash.
- **Port of Calder.** Container yards, cranes and a cargo ship. Land a helicopter on the ship's helipad for a stash.
- **Riptide Crew turf.** A fenced gang yard and warehouse at the docks. Walk in and the crew shoots. There is a $6,000 stash inside. The crew also has two technicals (armoured pickups with mounted guns) and a war rig. Provoke them and the armour comes after you.
- **Calder Refinery.** Fuel tanks, gas spheres and a flare stack. Blow up one tank and the rest go up in a chain, leaving fires behind.
- **Redline Stunt Park.** A race track with jump ramps. Drive north through the start line to begin a timed lap, hit the orange gates in order, and get paid for a fast lap. Your best time is saved.
- **Vance Island.** A mansion across an arched bridge, with armed guards, a pool and a roof helipad with an $8,000 stash. Vance security has two armoured SUVs and an armoured cash truck. Blow up the truck and it spills thousands in cash. Guards and gang members drop cash too.

Cars that end up in the sea sink, and you swim ashore. Boats that burn out sink too.

## Running it locally

The whole game is one file, `index.html`. Open it in a browser, or serve the folder with any static file server. It loads [three.js](https://threejs.org/) r128 from cdnjs, so it needs an internet connection.
