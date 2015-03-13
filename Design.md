#Overview
some stuff

#Platform
chrome and firefox

#Architecture
![](http://imgh.us/design.svg)

#User Screens

Openseadragon solves tiled image viewing but there are some issues when it comes to adding dynamic functionality like painting and layer switching. We're going to work with the dzi format for layers.

# Primary requirements
These are the most important requirements.



# Proposals

These are ideas that haven't been agreed on.

## Implementing painting

Pretend you are the client. You're displaying a tiled set of images at a certain resolution, and you've painted a bit. Now you zoom deeper into the next set of images. Are the effects still present in this layer? And if you zoom back out to your initial viewpoint, you expect the effects you've painted to be preserved. If you have enough memory to do that, then tiling only saves bandwidth.

### Proposal 1

Each client is drawing on an image. At any time, we know what the viewport for the client is. So the client needs to send deltas (what has changed in each step) to the backend. The backend records deltas, and periodically aggregates them and translates them into dzi's. This gets us an efficient undo/redo tree, solves the memory limit problem on the client and also helps for implementing saving.