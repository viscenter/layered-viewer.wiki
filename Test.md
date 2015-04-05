## Unit Testing
Unit testing will consist of supplying inputs to the backend (Django web server) and frontend (OpenSeaDragon, HTML5 canvas, JavaScript) respectively, and ensuring the correctness of the output. A list of specific tests follows. Testing methods will include error checking, boundary conditions, and code inspection.

####Backend
1. Test that the backend correctly launches on the deployment server.
2. Test that the backend reads given XML files correctly.
3. Test that the backend returns the correct tile requested by the frontend through the XML file.
4. Test that the backend fails gracefully (returns an error message without crashing) if given an improperly formatted XML file or one that points to a nonexistent image (tile).

####Frontend
1. Test that the canvas(es) correctly renders the image(s) served.
2. Test that the frontend correctly interprets a given JSON file.
3. Test that the frontend fails gracefully by returning an error message if given an incorrectly formatted JSON file, or the address given doesn't point to a JSON file.

## Integration/Function Testing
Integration/Function Testing will consist of testing each user input and ensuring the system responds correctly.
The list of tests follows.

1. When the user enters an address to a JSON file, system should attempt to load image set from that file.
2. When the user clicks the "+" button on the interface, or moves the mouse scroll wheel forwards, the layers should zoom in simultaneously. 
3. When the user clicks the "-" button on the interface, or moves the mouse scroll wheel backwards, the layers should zoom out simultaneously.
4. When the user clicks the button to switch foreground and background layers, the layers should retain their current position and zoom level, but switch places.
5. When the user 

## System Testing

## Customer/User Testing