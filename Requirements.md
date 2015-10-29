Requirements

Basic Requirements:
Set the size in pixels of the sprite
Set or adjust the number of frames for the sprite animation
Allow the user to modify the pixels of a sprite
You should represent a pixel as a (r,g,b,a) tuple where each element holds values from 0-255.
Provide a preview of the sprite animation cycle
The user should be able to adjust the frames per second of playback
There should at least be an option of seeing the playback at the actual size of the sprite
Save and load a project. All numbers in the project file should be represented by ASCII text. A project file should meet the following specification The height and width of a sprite frame specified by 2 integers with a space between followed by a \n newline. The number of frames represented by a single integer followed by a newline. Each frame in order from lowest to highest numbered where a frame is Starting at the top row and going to the bottom, list the pixels for each row as red green blue alpha values with spaces in-between two values. Finish a row with a newline. Do not add extra whitespace between color values or between rows or between frames. Use a sprite sheet project .ssp extension when saving.

Definitions:
Sprite: The programs representation of a sprite. A Sprite holds multiple frames and layers.
Buffer: A Sprite that is being edited. A Buffer saves the program history of actions on a sprite.
Window: A view into a Sprite. A Window can display a Sprite or provide an interface for the user to edit a Sprite.






Features:

Canvas Window: This will be the main drawing window. After the user selects a new sprite with the specified dimensions, a blank or transparent rectangle will appear in this window for the user to draw on with other tools. This will exist in the middle of the screen.
Tool Properties: A window that will exist on the right side of the canvas window that will display additional properties when the user selects a tool. If a tool doesn’t have any additional properties, this window will be grayed out.
Toolbar: This will be a widget on the left side of the editor and the canvas window. It will have a small width and a big length.
Tools: This will be a widget that contains various tools that perform operations on the buffer. Clicking on a “tool” will allow the user to perform an operation. Assume that the cursor changes when it hovers over the main canvas window for the specified tool unless specified otherwise, and the operation will only be applied after the user clicks on some region in the canvas window and the click is released.
Line tool: The user can create a straight line by clicking and dragging or by selecting two points.
Holding shift will cause the line to snap to an 45 degree angle.
Eraser: The user will be able to erase (to make white or transparent) a region of the buffer. The user will be able to resize the amount to erase from the tool properties.
Eyedropper: Select a pixel and change the foreground color to the color of the selected pixel.
Shapes: Allow the user to draw different shapes. We will support different rectangles and ellipses. The user will be able to specify different shapes in the tool properties window. After a click, the user will keep holding onto the mouse button and it will create a shape for that specified size. After a release, the operation is applied and the shape is drawn on the canvas window.
Brushes: This will be an extension of the pencil tool. In addition to all of the properties of the pencil tool, the tool properties window will also allow the user to change the width.
Shapes: The user can click to define the top-left corner of a shape and then drag and release to define the bottom-right corner.
The user will be able to create rectangles and ellipses.
Holding shift will force the width and height of the shape to be the same allowing the user to create squares and circles.
Holding alt will cause the initial click to define center of shape rather than the top.
The foreground color will be the stroke of the shape.
The background color will be the fill of the shape.
Pencil: The user can left-click a single pixel or drag across multiple pixels to set them to the foreground color. Right-clicking will set the pixels to the background color.
Fill bucket: Fill the specified contiguous region.  
Left-click will fill with the foreground color.
Right-click will fill with the background color.
Zoom: User can zoom into a specified region of the canvas. User can also determine the zoom level.
Palette: This will be some form of QT color picker. It will be a widget in which the user will be able to select a color. 
There will be another indication of foreground and background colors, where the user can switch between a selected foreground color and a background color through a shortcut key.
Menu Bar: This will be a menu bar along the top side of the editor. The menu bar will contain “File” and “Edit”.
File: There will be the options to open, create new, save, save as, and export.
New: A pop up input box will show and will allow the user to input specified dimensions of their sprite.
Transparent or arbitrary color background when new document.
Save: If the buffer is not tied to a file, a prompt will ask the user specify a file to save the buffer to. The buffer will be saved to the file and the buffer will be tied to the file. If the file has changed since the last time the user has saved, an indicator will be next to the file name in the title bar in a window.
Save As: The user is given a prompt to tie to the buffer to another file. The buffer is saved to the file.
Export: Allow user to export to GIF format.
Edit: User will have an option to undo and redo action. 
Undo: Revert back one state and undo last user action.
Redo: User can choose to redo the change, that was undone previously.

History: This will be a widget on the right side of the screen that shows the last twenty operations the user performed on a buffer. Clicking on an item in the list will change the state of the current buffer to the specified state previously.
Timeline: This will be a bar above the canvas window that shows the different frames for the sprite. Clicking on a frame will change the canvas window to that frame. There will be a new frame button on the right side that creates a new frame and a fresh canvas.
Shortcut keys: Select different tools using keyboard hotkeys. 
History: Create a stack that exists per frame. We can undo operations. User can revert the current work to specified state using the history window, as all user actions will be stored in a stack.  
Prompt when closing: Prompt user if they want to save the existing work, or to discard current work and quit program.
Onion skinning: If there are multiple frames in an image, the user can overlay a translucent preview of the preceding frames onto the current frame. The user should be able to adjust the opacity of the previous frames.


