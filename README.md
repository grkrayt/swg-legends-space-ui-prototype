# SWG Legends Space UI Prototype

> [!WARNING]
> This is just a prototype. It will break when the game gets new updates.

A cleaner space HUD for Star Wars Galaxies (made on SWG Legends): crosshair, speed, energy, shields and armor close together in the middle of the screen, and a radar that shows at a glance where everything is.

![The whole HUD in flight](previews/0_full_hud/full_hud_space.gif)

**Components:** [Center reticle](#center-reticle) · [Radar](#radar) · [Arrows](#arrows) · [Lead marker](#lead-marker) · [Crosshairs](#crosshairs) · [Files](#files) · [Install](#install)

## Center reticle

![Center reticle in space](previews/1_center_reticle/center_reticle_space.gif)

![Center reticle on light grey](previews/1_center_reticle/center_reticle_light.gif)

| Part | Shows |
|---|---|
| Blue arc, left | Speed. The white tick is your throttle. The part above the tick turns red while you boost |
| Green arc, bottom left | Booster energy |
| Red arc, right | Weapon capacitor. It turns dark red at the top when overcharged |
| Outer ring, blue | Shields: top half front, bottom half rear |
| Inner ring, red | Armor: top half front, bottom half rear |
| Numbers | Booster energy, speed, capacitor energy |

| | Space | Light grey |
|---|---|---|
| Cruise | ![](previews/1_center_reticle/cruise_space.png) | ![](previews/1_center_reticle/cruise_light.png) |
| Combat | ![](previews/1_center_reticle/combat_space.png) | ![](previews/1_center_reticle/combat_light.png) |
| Boost | ![](previews/1_center_reticle/boost_space.png) | ![](previews/1_center_reticle/boost_light.png) |
| Capacitor overcharged | ![](previews/1_center_reticle/overcharged_space.png) | ![](previews/1_center_reticle/overcharged_light.png) |

## Radar

| Space | Light grey |
|---|---|
| ![Radar in space](previews/2_radar/radar_space.gif) | ![Radar on light grey](previews/2_radar/radar_light.gif) |

- **Inside the screen outline:** the contact is on your screen.
- **On the middle ring:** exactly beside, above or below you.
- **Between the middle and the outer ring:** behind you. On the outer ring it is right behind you.
- **Square:** capital ship or station. **Blue frame:** your target. **Color:** friend or foe.

## Arrows

| Space | Light grey |
|---|---|
| ![Arrows in space](previews/3_arrows/arrows_space.gif) | ![Arrows on light grey](previews/3_arrows/arrows_light.gif) |

| White: your target is off screen in this direction | Red: you are being hit from this direction |
|---|---|
| ![](previews/3_arrows/target_arrow_space.png) | ![](previews/3_arrows/damage_arrow_space.png) |

## Lead marker

Where to aim so that your shots hit the moving target. It changes when the target comes into weapon range.

| Space | Light grey |
|---|---|
| ![Lead marker in space](previews/4_lead_marker/lead_marker_space.gif) | ![Lead marker on light grey](previews/4_lead_marker/lead_marker_light.gif) |

| | Space | Light grey |
|---|---|---|
| In range | <img src="previews/4_lead_marker/in_range_space.png" width="200"> | <img src="previews/4_lead_marker/in_range_light.png" width="200"> |
| Out of range | <img src="previews/4_lead_marker/out_of_range_space.png" width="200"> | <img src="previews/4_lead_marker/out_of_range_light.png" width="200"> |

## Crosshairs

Seven to choose from in the game's options.

![All seven in space](previews/5_crosshairs/all_crosshairs_space.png)

![All seven on light grey](previews/5_crosshairs/all_crosshairs_light.png)

## Files

| File | Holds |
|---|---|
| `files/ui/ui_hud_space_ship_reticle.inc` | Center reticle and crosshairs |
| `files/ui/ui_hud_space_radar.inc` | Radar |
| `files/ui/ui_hud_space.inc` | Arrows and lead marker |
| `files/texture/_grk_ui_holo_*.dds` | Pictures for the arcs and rings |

## Install

1. Close the game.
2. Back up any files with the same names in the game's `ui` folder.
3. Copy the `ui` and `texture` folders from `files` into the game folder. Install all of the files together: they depend on each other.
4. Start the game.

To remove it, delete these files again, then put your backup back if you made one.

## License and disclaimer

[MIT](LICENSE) for the original work in this repository, provided as is and without warranty.

This is an unofficial fan project. It is not affiliated with or endorsed by Lucasfilm, Disney, Sony Online Entertainment, Daybreak, SWG-Source or SWG Legends. Star Wars and Star Wars Galaxies are trademarks of their owners.
