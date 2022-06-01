The PlaneShift module uses ArUco markers due to their easiness of detection.

You can download [here (planeshift-markers.odt)](https://github.com/foundry-planeshift/module/files/8812980/planeshift-markers.odt) a printable document with ArUco markers in the correct dimensions to be used with this module.

If you'd like to create more or different markers, you can generate and download from [Okalechev's online aruco marker generator](https://chev.me/arucogen/). After downloading them, you'll need to resize them to the following dimensions:

- **Marker size**: 1.94 cm
- **White border size:** 0.3 cm
- **Total size:** 2.54 cm

These are the ratios that I found to work the best, using 2.54 cm (1 inch) as the conventional size for miniatures with a big enough white border which is necessary for proper marker detection.

The first four marker IDs:

- ID 0 - Top left
- ID 1 - Top right
- ID 2 - Bottom right
- ID 3 - Bottom left

are reserved to indicate the battle area. All other markers from there are free to be used as a player marker.