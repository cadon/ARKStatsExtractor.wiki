## Overview

(more details to follow)

In ARK:
 1) Setup ARK with Filmmaker's mod bluescreen, or similar simple background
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
 
