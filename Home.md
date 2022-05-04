
# PlaneShift module

PlaneShift is a [FoundryVTT](https://foundryvtt.com/) module that allows [ArUco markers](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html) 
to be tracked within Foundry when using an horizontally mounted TV. This allows for a simple and cheap way to play with physical tokens on a digital system.

The system uses printed ArUco markers and a webcam for the tracking.
The software is split into two components:
## Server
The server is where the computer vision processing is done.

See [the server page](https://github.com/foundry-planeshift/server).

## Module
The FoundryVTT module's responsibility is to poll the server for physical tokens' position on the
TV and update their digital counterparts.

### Module settings

![Settings](images/settings.png)

### Video settings

The video settings allow you to see through the eyes of the server. It provides you with an video stream of the webcam with some computer vision information super-imposed.

The video settings also allow you to do two things:

#### **Calibrate camera**

#### **Select battle area**

Before the module can ask the server for the tokens' position, it needs to know in which area FoundryVTT will be displayed. 

We call this area, the ***battle area***. Telling PlaneShift where the battle area is located, is done by placing the ***battle area tokens*** on each corner of the TV's screen. 

*These battle area tokens are reserved for this process and cannot be used as player tokens.*

![No battle area](images/no-roi.png)

Once the tokens are placed and PlaneShift recognizes them, it will overlay a rectangle in red showing the area. If you're satisfied with the location of the battle area, you can press the **Select battle area** button. This will tell the PlaneShift server to start tracking other tokens.

![Video ettings](images/video-settings.png)

The right-side video stream should now show the area previously selected, the battle area overlay should have turned from red to green and other tokens should now be tracked by PlaneShift and show their ID and relative position on the battle area.


#### Detection