# OUTDATED & UNDER CONSTRUCTION

# Using the hud

## Casual toggle

// insert gif of casual switch

The HUD can be switched between Jump Mode and Casual Mode by clicking the logo on the main menu. Jump Mode aims to add extra functionality and remove irrelevant elements.

| **Feature**                    | **Jump Mode**                                                                | **Casual Mode**                                                     |
| ------------------------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Matchmaking Dashboard**      | Disabled                                                                     | Enabled                                                             |
| **Pause Menu**                 | Utility buttons enabled                                                      | Utility buttons disabled                                            |
| **Ammo**                       | Centered in minmode, customization option to hide completely                 | No minmode                                                          |
| **Cow Mangler**                | Small centered bar in minmode                                                | No minmode                                                          |
| **Uber Percentage**            | Centered in minmode                                                          | No minmode                                                          |
| **Demo sticky count**          | Centered & lower ypos in minmode, customization option to disable completely | No minmode                                                          |
| **Killstreak Counter**         | Disabled                                                                     | Enabled                                                             |
| **Class Selection**            | Soldier & Demo Only                                                          | All Classes                                                         |
| **Team Menu**                  | Large 'Join' & 'Spectate' buttons                                            | Typical team menu                                                   |
| **Scoreboard**                 | Minimal, no team colors, no team names                                       |                                                                     |
| **Player Health**              | Hidden in minmode                                                            | No minmode                                                          |
| **TargetID**                   | No health value, larger font, different ypos                                 | Health value enabled, smaller font, centered ypos, team colored bar |
| **Contracts available thingy** | Disabled                                                                     | Enabled                                                             |
| **Config**                     | Teamstatus disabled                                                          | Teamstatus enabled                                                  |

## Using speedos

Speedos can be toggled on and off using the buttons on the pause menu in Jump Mode. Soldier speedos & demo speedos are seperate groups of speedos that can be customized seperately. Bar speedos are designed specifically for demo airpogo.

## Skeys & Pipetimer

SKeys can be toggled on and off using the button on the pause menu while in Jump Mode. Your movement and fire keys must be rebound for SKeys to work, these new binds are aliases for `testhudanim` commands meaning SKeys will not function on servers without `sv_cheats` enabled.

Demoman's pipe timer works similarly and your keys must also be rebound for it to function.

I recommend rebinding your _jump_ and _quickswitch_ keys in `#jumpconfig.cfg` and `#casualconfig.cfg` as TF2 has some hardcoded actions that don't work with aliases. Because of this, JumpHUD's jump bind cannot exit a taunt and quickswitch bind cannot exit the taunt or eureka effect menus.

## Pause menu buttons

The following utility buttons have been added to the pause menu in Jump Mode:

- Toggle Speed Graphs
- Toggle Show Keys
- Toggle HUD Min Mode
- Toggle Tempus HUD
- Toggle Net Graph
- Toggle Chat
- Toggle Map Pop-Up Text
- Bounce Check
- Toggle Luxels
- Toggle Show Triggers
- Toggle Draw Clip Brushes
- Toggle Full Bright
- Clear Sprays

## Save Locations

Buttons to toggle between different save location slots have been added to the pause menu in Jump Mode. The '1-10' buttons change which save location is selected for the save & load buttons & binds.

# Customization

# Soldier & Demo Speedos

The following options can be customized in the Solder & Demo speedo pages

- All Speedos
     - Active Speedos
          - Lets you choose which speedos are active and in what order
     - Size
     - Rounding
     - Shadows
     - Dynamic Colors
          - Main
          - Close
          - Good
- Heighto
     - Dynamic Colors
          - Main
          - Double
          - Triple
          - Max Velocity
- All Speedos Individually
     - Static Color

# Config customization

## Casual & Jump Config

`#jumpconfig.cfg` & `#casualconfig.cfg` will automatically be executed when switching modes and on startup for the currently active mode.

## Casual & Jump Class

These function like normal class config files except the files in `##jump_class_config/` & `##casual_class_config/` will only be executed while their respective mode is enabled. For these to function you must add the following aliases to their respective config files in `tf/cfg` (eg; add `jh_scout_config` to `tf/cfg/scout.cfg`).

# Advanced customization

## Changing dynamic color ranges

## Enabling speedos in casual
