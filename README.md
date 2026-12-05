# Port Calder

A chunky, sun-soaked open-world toy city on a bay, playable in the browser. Jack any car or boat, shoot it out with the cops, or break into Fort Calder, the army base south of the city, and steal a tank, an attack helicopter or a fighter jet. Rockets, tank shells and hard crashes punch holes in buildings until they come down, and blasts crater the roads.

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

In tanks, armoured trucks, gunships and jets, left click fires the gun and right click fires the heavy weapon.

Fighter jets: hold W to throttle up. The jet lifts off at about 140 km/h, then its nose follows the mouse (A and D bank harder). Space climbs, Shift dives, S throttles back. Near the edge of the map the jet banks back toward the city by itself.

At four stars a police chopper joins the chase. Put your crosshair on it to lock on: every weapon then aims at it, and rockets and shells home in. Shoot it down and the next one takes about 35 seconds to arrive.

Hold five stars for 30 seconds and the army is deployed. Tanks, armoured trucks and jeeps hunt you on the roads, soldiers jump out when you are on foot, a gunship circles overhead firing its chain gun and rockets, and fighter jets fly bombing runs across your position every 20 seconds or so. The HUD counts down before they arrive. Lock on to the gunship and jets to shoot them down. The army stands down once you drop below four stars.

Toro V12 supercars are low wedge-shaped cars with scissor doors, and the fastest cars in the city. You start on the sidewalk next to a green one with its doors up. More turn up in traffic, in parking spots and outside the Vance Island mansion. The doors drop shut when you drive off and swing back up when you get out.

Boats: W throttles, S reverses, A and D steer. Press E near a jetty or the shore to hop out; anywhere else you swim ashore. Police boats come after you on the water when you are wanted.

## Places to go

- **Downtown and the neighbourhoods.** The city follows the coastline instead of a square grid, with taller towers in the centre.
- **Fort Calder.** The army base, with tanks, armoured trucks, gunships and three fighter jets on the air strip. Soldiers open fire on trespassers.
- **Calder Marina.** Wooden jetties on the bay with a speedboat, a dinghy, a yacht and a police boat tied up. More boats sit at the docks and off Vance Island, and a stash floats on a buoy out in the bay.
- **Calder Hills.** A headland of rolling hills west of the bay, with the CALDER letters on the slope and a dirt trail up to a lookout with a radio mast. Drive the trail to the summit for a stash.
- **Port of Calder.** Container yards, cranes and a cargo ship. Land a helicopter on the ship's helipad for a stash.
- **Riptide Crew turf.** A fenced gang yard and warehouse at the docks. Walk in and the crew shoots. There is a big stash inside.
- **Calder Refinery.** Fuel tanks, gas spheres and a flare stack. Blow up one tank and the rest go up in a chain, leaving fires behind.
- **Redline Stunt Park.** A race track with jump ramps. Drive north through the start line to begin a timed lap, hit the orange gates in order, and get paid for a fast lap. Your best time is saved.
- **Vance Island.** A mansion across an arched bridge, with armed guards, a pool and a roof helipad with a stash.

Cars that end up in the sea sink, and you swim ashore. Boats that burn out sink too.

## Running it locally

The whole game is one file, `index.html`. Open it in a browser, or serve the folder with any static file server. It loads [three.js](https://threejs.org/) r128 from cdnjs, so it needs an internet connection.
