# ctutorial

Warfork gametype for farmz0r. Utilizes an exploit in the gametype system to allow the "server-side" gametype to set Cvars on the client side.


## HOW TO MAP

<img src=".github/assets/Screenshot_20260518_033540.png" alt="Screenshot">

1. Create your map in Netradiant-Custom
2. Wherever you want to modify a cvar, create a brush.
    1. Give that brush the `common/trigger` texture
    2. Hit the "N" key to open the entity inspector (View -> Entity Inspector)
3. Change the `classname` of the brush to `trigger_cvar`

To set a cvar for the trigger to toggle, add the `targetname` property, with the value being whatever cvar is to be triggered (See Image, example used is `cl_flip`).

To set a base (starting) value for the trigger, add the `target` property to the entity. (See Image, example used is `0`)

> An example map can be found here: `maps/wowza.map`
