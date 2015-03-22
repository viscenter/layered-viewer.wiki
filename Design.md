#Overview
The client viewer will use tiled imaging in order to support large, high resolution images. In order to achieve this there will be a backend that hosts tiled image pyramids. As the user pans and zooms, the client application will request tiled images to be served to the viewer. These will be prepared on HTML5 Canvas elements and then rendered on screen.

#Platform
The application will be developed to be compatible with the following desktop browsers:
- Google Chrome Version 39
- Mozilla Firefox Version 36

#Architecture
![](http://imgh.us/design.svg)
At all times, there will be a foreground image and a background image (shown inside the flashlight). Each of these will be rendered on an HTML5 Canvas element inside the client viewer. In order to create the flashlight effect, circular clipping will be applied to the area around the cursor on the image in the foreground canvas. The foreground will be rendered over the background with the effect of a hole cut through the foreground, allowing the user to see the background image through the flashlight. 

The customer has recently expressed interest in rendering large images at high resolution, which has changed the project requirements and architecture. Instead of rendering the entire image inside of the canvas element, we will use image tiling. Image tiling breaks down a large image into multiple sections at multiple resolutions. For example an image tile directory may have the complete image at a low resolution, followed by quadrants of the image in a medium resolution, and sub-quadrants at a higher resolution. The idea is that as the user pans and zooms, the client application can request only the high resolution portions of the image that are needed for rendering. This effect can be observed in online mapping applications which load portions of the maps in chunks as the user quickly pans and zooms. The benefit of this approach is that the user can zoom in to incredible detail without having to load massive image files into the browser. The primary use of this application is observing fine details, so it is important that this be possible in order to progress the application from a neat viewer to one that is really practical for observing change.

For our purposes we will use OpenSeaDragon which is a client-side JavaScript library enabling image tiling, with pan and zoom. As the user pans and zooms, OpenSeaDragon will request image portions from our image hosting server.

As the django (Python) backend receives requests for image tiles, it will use the Deep Zoom Image (DZI) format in order to organize and send back the tiles. DZI has an XML file for each tiled image pyramid which defines the available tiles and their organization. Since the client-side program will be using OpenSeaDragon which requests specific tiles, the backend need only serve the requested tiles as specified in the XML file for that image.

In addition to each image being organized on the backend as a tiled image pyramid, the images are organized into sets. Each set is comprised of multiple "pages", each of which has various "layers". One of these layers is a tiled image pyramid of its own. For example in an image set for the Chad Gospels manuscript, there would be a "page" for each page of the manuscript. The user can use the x/z buttons on the keyboard in order to navigate through these pages and find the page they want to view. Once there, there will be multiple layers available for both the foreground and background. The user can use the arrow keys or w/a/s/d in order to switch the foreground or background image. Each time the user changes the image being viewed, new tiles are requested from the backend.

In order to organize the image sets we will use the JavaScript Object Notation (JSON) format. One example of an image set stored in this format is as follows:

```
[
    ["130",[
        ["1929","http://i.imgur.com/kZIxe1M.jpg"],
        ["1962","http://i.imgur.com/hGn3zZY.jpg"],
        ["2003","http://i.imgur.com/sMnwUl5.jpg"],
        ["2010","http://i.imgur.com/OpH6k13.jpg"]
    ]],
    ["143",[
        ["1962","http://i.imgur.com/IzscS6I.jpg"],
        ["2003","http://i.imgur.com/ss6dPpx.jpg"],
        ["2010","http://i.imgur.com/2EAi185.jpg"]
    ]],
    ["eye",[
        ["manual","http://i.imgur.com/yYEh4pH.jpg"],
        ["training","http://i.imgur.com/I7kydTB.jpg"]
    ]],
    ["spine",[
        ["before","http://i.imgur.com/HmuYoTQ.jpg"],
        ["after","http://i.imgur.com/EXmkZIo.jpg"]
    ]],
    ["brain",[
        ["A","http://i.imgur.com/ZXtiAvu.jpg"],
        ["C","http://i.imgur.com/i4e2o28.jpg"],
        ["B","http://i.imgur.com/FMaaBJ8.jpg"]
    ]],
    ["helen",[
        ["a","http://i.imgur.com/VoEbsZU.jpg"],
        ["b","http://i.imgur.com/WXTwlqD.jpg"],
        ["c","http://i.imgur.com/tDecIgE.jpg"],
        ["d","http://i.imgur.com/IRcqoyw.jpg"],
        ["e","http://i.imgur.com/Wzx7zBP.jpg"],
        ["f","http://i.imgur.com/1qXcTUQ.jpg"],
        ["g","http://i.imgur.com/xIKH6Fu.jpg"],
        ["h","http://i.imgur.com/61lbDD3.jpg"],
        ["i","http://i.imgur.com/kDIsPlR.jpg"],
        ["j","http://i.imgur.com/i4zGiQX.jpg"],
        ["k","http://i.imgur.com/fjfLnPc.jpg"],
        ["l","http://i.imgur.com/kwJEBkL.jpg"]
    ]]
] 
```
Here we can see that the set has a name for each "page" as well as a name for each "layer" within the page. The names of the pages/layers will be displayed to the viewer at all times so they know what they are looking at.

The user can organize their own JSON files in order to specify how they want images organized and where the tiled image pyramids are stored. In the above JSON example the URLs point to complete images, but in the future they will point to the backend server and will point to a tiled image pyramid rather than one image file. We will write tools (short scripts) specifically for this customer which will organize their image directory into a JSON for the viewer and which will also tile the images and host them on our server. This way the customer can start with the images organized in a directory structure as they are now, and will end with the image viewer having access to an organized corpus of tiled images. 

#User Screens
The user will, upon visiting the web page, see the below screen, although the image will be either the foreground image in their saved image set, or a default image chosen by the developers. On the screen will be the foreground image, the flashlight tool, and options in the top right to view help regarding the controls, an option to add images to the set, an option to cycle through registered image sets, and options to pan and zoom.
![](http://i.imgur.com/zVeeRDR.png)

#User Scenarios
The user has two primary use scenarios, elaborated upon below:
##Using existing image set
If the user wishes to use an existing image set, they may select from the extant ones by using the menu "images" in top left.
##Creating image sets
If the user wishes to create a new image set, they may select the "new image set" option (which is currently not available). This option will create a javascript windowed form in which the user can add links to images they wish to be in the set. When the user is finished, they will click a button labeled "create set", and be prompted to give the name of the set. When each link is added, the JSON file will be updated appropriately.

#Sizing Estimate
The final user interface will be a single webpage. We estimate the page will require around 200-300 lines of HTML and CSS formatting. The bulk of the code will be in the JavaScript client application which will render the images and will send requests to the backend hosting the image pyramids. We estimate this interface will be 500-1000 lines of JavaScript. The backend is responsible only for serving the images and we believe this can be accomplished with 100-200 lines of Python.