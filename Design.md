#Overview
Inspired by a need to better understand how ancient manuscripts physically degrade over time, we are developing this tool to visualize layered sets of image data. Multiple layers, or photographs of the same object, can be viewed simultaneously.

Previously when observing changes in between image layers, it was necessary to flip entirely between images. With only two layers, some side-by-side comparison is useful through a slider interface such as this one: http://www.abc.net.au/news/specials/typhoon-haiyan-photos-before-after/ However, this useful form of direct comparison was not possible with three or more layers.

This novel interface allows a user to visualize changes in between any number of layers easily and without the need of complex software tools such as Adobe Photoshop. The "flashlight" concept allows for intuitive viewing of layered sets of images.

#Platform
The application will be developed to be compatible with the following desktop browsers:
- Google Chrome Version 39
- Mozilla Firefox Version 36

#Architecture
![](http://imgh.us/design.svg)
At all times, there will be a foreground image and a background image (shown inside the flashlight). Each of these will be rendered on an HTML5 Canvas element inside the client viewer. In order to create the flashlight effect, circular clipping will be applied to the area around the cursor on the image in the foreground canvas. The foreground will be rendered over the background with the effect of a hole cut through the foreground allowing the user to see the background image through the flashlight. 

The customer has recently expressed interest in rendering large images at high resolution, which has changed the project requirements and architecture. Instead of rendering the entire image inside of the canvas element, we will use image tiling. Image tiling breaks down a large image into multiple sections at multiple resolutions. For example an image tile directory may have the complete image at a low resolution, followed by quadrants of the image in a medium resolution, and sub-quadrants at a higher resolution. The idea is that as the user pans and zooms, the client application can request only the high resolution portions of the image that are needed for rendering. This effect can be observed in online mapping applications which load portions of the maps in chunks as the user quickly pans and zooms. 

For our purposes we will use OpenSeaDragon which is a client-side JavaScript library enabling image tiling, with pan and zoom. As the user pans and zooms, OpenSeaDragon will request image portions from our image hosting server.

As the django (Python) backend receives requests for image tiles, it will use the Deep Zoom Image (DZI) format in order to organize and send back the tiles. DZI has an XML file for each tiled image pyramid which defines the available tiles and their organization. Since the client-side program will be using OpenSeaDragon which requests specific tiles, the backend need only serve the requested tiles as specified in the XML file for that image.

#User Screens

#User Scenarios
##Using existing image set
##

Openseadragon solves tiled image viewing but there are some issues when it comes to adding dynamic functionality like painting and layer switching. We're going to work with the dzi format for layers.

# Primary requirements
These are the most important requirements.



# Proposals

These are ideas that haven't been agreed on.

## Implementing painting

Pretend you are the client. You're displaying a tiled set of images at a certain resolution, and you've painted a bit. Now you zoom deeper into the next set of images. Are the effects still present in this layer? And if you zoom back out to your initial viewpoint, you expect the effects you've painted to be preserved. If you have enough memory to do that, then tiling only saves bandwidth.

### Proposal 1

Each client is drawing on an image. At any time, we know what the viewport for the client is. So the client needs to send deltas (what has changed in each step) to the backend. The backend records deltas, and periodically aggregates them and translates them into dzi's. This gets us an efficient undo/redo tree, solves the memory limit problem on the client and also helps for implementing saving.