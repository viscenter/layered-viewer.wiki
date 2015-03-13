# Client
The image viewer is written in Javascript. It is tested on Chromium and Firefox.
## Core (essential features)
+ Pan/zoom: While viewing a set of images, the user should be able to focus on certain areas. This will be accomplished with pan/zoom functionality similar to that one would use in a map interface. Provided by OpenSeadragon.
+ Share images: The user should be able to load a set of images into the viewer using a common format such as JSON. It should also be possible to construct an image set through an interface in the viewer. After the user has an image set constructed they should be able to easily share the set of images with others.
+ Download images: If the user discovers something interesting while using the viewer, they should be able to easily save a snapshot of their view of the interface.

## Secondary (stretch goals in decreasing order of priority)

+ Support for painting transparency onto layers: Rather than only 0 or 100% opacity, the viewer should allow transparent layers so the differences between layers can be seen more clearly.
+ Project versioning. It should be possible for users of the image viewer to save their current images and the state of the viewer as JSON, and be able to share them. We should be able to do this by storing project maps as JSON as Github gists. 