#Requirements
----
### Basic Requirements:
1. Set the size in pixels of the sprite
2. Set or adjust the number of frames for the sprite animation
3. Allow the user to modify the pixels of a sprite
  1. You should represent a pixel as a (r,g,b,a) tuple where each element holds values from 0-255.
4. Provide a preview of the sprite animation cycle
  2. The user should be able to adjust the frames per second of playback
  3. There should at least be an option of seeing the playback at the actual size of the sprite
5. Save and load a project. All numbers in the project file should be represented by ASCII text. A roject file should meet the following specification
- The height and width of a sprite frame specified by 2 integers with a space between followed by a \n newline. 
- The number of frames represented by a single integer followed by a newline.
- Each frame in order from lowest to highest numbered where a frame is
- Starting at the top row and going to the bottom, list the pixels for each row as red green blue alpha values with spaces in-between two values. Finish a row with a newline. Do not add extra whitespace between color values or between rows or between frames. 
- Use a sprite sheet project .ssp extension when saving.
-
----
-
### Features:
* Layers: have layers that are stacked on top of each other per frame.
* Brushes: change size, blending.
* Shapes: drag and drop to create circles and squares.
* Eyedropper: select a pixel and use that as the foreground color.
* Have foreground and background color modes.
* Shortcut keys: select different tools.
* Eraser: be able to 
* History: create a stack that exists per frame. We can undo operations.
* Line tool: drag and drop to create lines.
* Export as gif: export the sprite as gif.
* Selection tool: select a group of pixels (rectangles).
* Prompt when closing: prompt user if they want to save.
* Zoom: zoom.
* Transparent or arbitrary color background when new document.
* Fill bucket.
* Onion skinning. 