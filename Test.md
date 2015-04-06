## Unit Testing
Unit testing will consist of supplying inputs to the backend (Django web server) and frontend (OpenSeaDragon, HTML5 canvas, JavaScript) respectively, and ensuring the correctness of the output. A list of specific tests follows. Testing methods will include error checking, boundary conditions, and code inspection.

####Backend
1. Test that the backend launches on the deployment server.
2. Test that the backend returns the tile requested by OpenSeaDragon.

####Frontend
1. Test that the canvas(es) renders the image(s) served.
2. Test that the frontend correctly interprets a given JSON file.
3. Test that the frontend fails gracefully (returns an error message without crashing, then returns to the default state of serving the default image set) if given an incorrectly formatted JSON file, or the address given doesn't point to a JSON file.
4. Test that OpenSeaDragon fails gracefully if given an improperly formatted XML file or one that points to a nonexistent image (tile).
5. Test that OpenSeaDragon parses given XML files correctly.

## Integration/Function Testing
Integration/Function Testing will consist of testing each user input and ensuring the system responds as stated in the requirements.
The list of tests follows.

1. When the user enters an address to a JSON file, system should attempt to load image set from that file.
2. When the user clicks the "+" button on the interface, or moves the mouse scroll wheel forwards, the layers should zoom in simultaneously. 
3. When the user clicks the "-" button on the interface, or moves the mouse scroll wheel backwards, the layers should zoom out simultaneously.
4. When the user clicks the button to switch foreground and background layers, the layers should retain their current position and zoom level, but the image sets should switch between foreground and background.
5. When the user clicks the indicated button on the page, the foreground image should advance to the next image in the set. This should allow for cycling though image sets, wherein the last image points to the first.
6. When the user clicks the indicated button on the page, the background image should advance to the next image in the set. This should allow for cycling though image sets, wherein the last image points to the first.
7. When the user holds the mouse down within the bounds of the canvas and drags, the foreground and background layers should simultaneously pan in the direction opposite to dragging.
8. When the user clicks the download button, the system should take a snapshot of the canvas and send it to the user as an image file.
9. When the user moves the mouse around the canvas, the user should be able to see the background image within a circle or square of adjustable radius around the mouse (this is the flashlight).
10. When the user clicks the appropriate button, the shape of the flashlight should toggle between circle and square.
11. When the user adjust the slider, the radius of the flashlight should change accordingly.
12. When the user adjusts the browser window size, the size of the canvas and positioning of the ui elements should adjust so as to remain usable.
 
## System Testing
The system testing consists of ensuring that the backend remains functional and the system works on the browsers and browser versions noted in the requirements. The list of tests follows.

1. The server (infoforest.vis.uky.edu) should run continuously. Aforementioned backend unit tests will be run on this server.
2. The system should work on Google Chrome Version 39 and Mozilla Firefox Version 36. Aforementioned frontend unit tests, as well as function tests, will be run on these browsers and versions.

## Customer/User Testing
Customer Testing can be performed by members of the Vis center who will be using the layered image viewer. Specifically, Dr. Brent Seales and Seth Parker can provide feedback on system functionality and UI design.