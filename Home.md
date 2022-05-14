
# PlaneShift module

PlaneShift is a [FoundryVTT](https://foundryvtt.com/) module that allows [ArUco markers](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html) 
to be tracked within Foundry when using an horizontally mounted TV. This allows for a simple and cheap way to play with physical tokens on a digital system.
The system uses printed ArUco markers and a webcam for the tracking.

The FoundryVTT module's responsibility is to poll the server for physical tokens' position on the
TV and update their digital counterparts.

If you're looking for the server's documentation, see [the server page](https://github.com/foundry-planeshift/server).


## Module settings

![Settings](images/settings.png)

## Video settings

The video settings allow you to see through the eyes of the server. It provides you with an video stream of the webcam with some computer vision information super-imposed.

To setup PlaneShift follow the next steps:

### 1. **Calibrate camera** (optional)

### 2. **Select battle area**

Before the module can ask the server for the tokens' position, it needs to which area in the video is part of the TV. 

This is called the ***battle area***. Telling PlaneShift where the battle area is located is done by placing the ***battle area tokens*** on each corner of the TV's screen. 

*These battle area tokens are reserved for this process and cannot be used as player tokens.*

![No battle area](images/no-roi.png)

Once the tokens are placed and PlaneShift recognizes them, it will overlay a rectangle in red showing the area. If you're satisfied with the location of the battle area, you can press the **Select battle area** button. This will tell the PlaneShift server to start tracking other tokens.

![Video settings](images/video-settings.png)

The right-side video stream should now show the area previously selected, the battle area overlay should have turned from red to green and other tokens should now be tracked by PlaneShift and show their ID and relative position on the battle area.


### 3. Link physical to digital tokens

Once the *battle area* has been selected, the last necessary step is to link the physical token to its digital counterpart. On the Token Configuration for each token there should now be a **PlaneShift** subsection in the *Identity* tab. There you can find the ***Physical token*** input field. By filling in the *physical token's* ID (as seen in the overlay of the video settings), both tokens will now be linked.

The dropdown menu will show all *physical token* IDs recognized by the webserver and that are shown in the video settings.

![Token settings](images/token-settings.png)

### 4. Enable token tracking

<!-- <table>
 <tr> -->
   <!-- <td style="border: 0;"> -->
<!-- <html> -->
   <img align="left" src="images/control-buttons.png">
   <!-- </td> -->
   <!-- <td style="border: 0;"> -->
   <p>
      On the control button on the left side of the main canvas, there is a new menu button for PlaneShift. <br>
      Selecting this button will show two new buttons: <br>
      - The <b>enable button</b>, which is used to enable tracking. <br>
      - The <b>video settings button</b>, which will open the video settings dialog discussed above. <br>
      <br>
      The <b>enable button</b> acts as both a button to enable tracking and also as an indicator of whether the module can connect to the server. <br>
      If the button is <b style="color: green;">green</b>, then the module was able to find the server. If it's <b style="color: red;">red</b>, it wasn't. <br>
      Another thing to take into account is that everytime the canvas is reloaded, i.e. by reload the application or by switching scenes, the tracking will be disabled. This is to give the players the chance to reposition their physical tokens from scene to scene without the tracking possibly ruining areas hidden by fog by automatically moving their digital tokens to where their physical tokens were left from the previous scene.
   </p>
<!-- </html> -->
   <!-- </td>
 </tr>
</table> -->
