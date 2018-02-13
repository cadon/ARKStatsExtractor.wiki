Some information for creating new creature images. ASB requires two images - one using colors to show regions and the other to show lightness. Although many of the original images were created in ARK Dev Kit, you can create your own ingame.

Instructions are shown for the ingame portion and using GIMP to process the output, but other tools would work.

## Overview

In ARK:
 1) Setup ARK with Filmmaker's mod bluescreen, or similar simple background
 1) LeaveMeAlone, Fly  (spectator mode does not work for this)
 1) Set to night, cancel weather
 1) Disable creature movement
 1) Spawn creature
 1) Position any lights needed
 1) Position yourself (remembering final image will be square)
 1) Enable global pause to stop all movement
 1) Set all regions to white, then capture screenshot
 1) Set all regions to their key colors, then capture screenshot

Image processing:
 1) Load both screenshots as layers of the same image
 1) Crop the image to a square region
 1) Remove the background (full alpha)
 1) Duplicate the white image and invert it
 1) Use layer modes to Overlay the inverted layer over the color mask, removing dark areas
 1) Scale the image to 256x256
 1) Export the original white layer to `<Species>.png`
 1) Export the overlayed color mask to `<Species>_m.png`

Testing:
 1) Ensure ASB has no creature selected in its library
 1) Remove the existing cache
 1) Copy your new images across
 1) Select a creature of the correct species
 
## Detailed Process

In ARK:

 1) You'll need a plain-color background to aid background removal later on. It may be possible to use a clear patch of sky, but the [Ark Filmmakers Kit](https://steamcommunity.com/sharedfiles/filedetails/?id=645735492) makes the process easier:\
`gfi filmmaker`
 1) God mode, not spectator mode  (which does not allow interacting with a target):\
`LeaveMeAlone | Fly`
 1) Set to night, cancel weather:\
`SetTimeOfDay 2:00 | CE stoptime` (but the actual time needed seems to depend on your day/night cycle settings)
 1) Turn off ambient occlusion option (removes some shadows).
 1) Disable creature movement:\
`PlayersOnly`
 1) Spawn creature:\
`spawndino "Blueprint'/Game/PrimalEarth/Dinos/Dodo/Dodo_Character_BP.Dodo_Character_BP'" 500 0 0 120`
 1) Position any lights needed then adjust gamma to give a clear image. You want a good balance between not too many dark patches and not over exposed, e.g. `gamma 1.1`
 1) Position yourself, remembering final image will be square, and ensuring you are still targeting the creature.
 1) Enable global pause to stop all movement (you will no longer be able to look around):\
`SetGlobalPause true`
 1) Set all regions to white:\
`SetTargetDinoColor 0 18 | SetTargetDinoColor 1 18 | SetTargetDinoColor 2 18 | SetTargetDinoColor 3 18 | SetTargetDinoColor 4 18 | SetTargetDinoColor 5 18`
 1) Capture the first screenshot, used for blending. Ensure you capture the entire screen.
 1) Set all regions to their key colors:\
`SetTargetDinoColor 0 1 | SetTargetDinoColor 1 2 | SetTargetDinoColor 2 3 | SetTargetDinoColor 3 5 | SetTargetDinoColor 4 4 | SetTargetDinoColor 5 6`
 1) Capture the second screenshot, used for region masking. Ensure you capture the entire screen.
 1) Turn off global pause:\
`SetGlobalPause false`

Image processing, using [GIMP](https://www.gimp.org/) as an example:
 1) GIMP can capture the screenshots, resulting in two separate images of the entire game screen.
 1) Copy the entire color region mask image and paste it as a layer in the white/blend image (Paste As -> New Layer).
 1) Use the crop tool to crop the image to a square region containing the creature. Setting 'Fixed: Aspect ratio' to '1:1' forces the crop to be square.
 1) Ensure both layers have Alpha channels (right click layer, Add Alpha Channel)
 1) Create a selection for the background (using a combination of the Fuzzy Selection Tool and the lasso).
 1) Erase the background of both layers (using the same selection).
 1) Duplicate the white blend layer (right click layer, Duplicate Layer) and invert it (Colors -> Invert).
 1) Move the inverted layer to the very top. You should now have inverted, then colors, then the plain white image.
 1) Select the inverted layer and set its mode to Overlay (setting is above the list of layers, above Opacity) - you should see the color mask image brighten up in the dark spots.
 1) Image->Scale Image to 256x256.
 1) Show only the original white layer and File->Export to `<Species>.png`
 1) Show only the inverted and color mask layers then File-Export to `<Species>_m.png`
