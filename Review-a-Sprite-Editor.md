###Piskel:
Advantages:
Piskel has a lot of great layer support, and the ability to be it's own web application without the user to download it. It can export and save files, and has the ability to edit the canvas size. Another great feature is the "onion skin", which draws the previous frame onto a new frame, but with a lower opacity so that the user can use the previous frame as a reference. The design of Piskel contains a main canvas that allows the user to draw pixels, and a preview pane on the top right that shows the current sprite animation. There are also keyboard shortcuts for most of the tools and commands.

Disadvantages:
Piskel doesn't have a lot of tools to edit the canvas compared to more traditional photo editing tools such as Photoshop. For example, there is no gradient tool and the pencil tool is fairly limited to drawing pixels at a time compared to brush tools found on other photo editors that can create different brush strokes. When using the move tool and dragging the image outside of the canvas, Piskel doesn't remember the previous drawn images and actually deletes them. 

-----

###Asesprite:
Advantages:
- Very intuitive layout of layers and frames (frames laid out horizontally, layers organized vertically) in the bottom.
- Ability to name layers for better organization. Arrow-key navigation between different layers/frames.
- Preview window is separate and can be hidden.
- Toolset is fairly complete, allows defining custom size brushes. Has onion skins, gradients, not that I know what those are.
- Can save in various image formats and custom format. 
- Can undo arbitrarily many operations as far as I can tell.

Disadvantages: 

I can't see any. The UI is not very pretty and pixellated. 

-----

###GrafX2:
Advantages:
- Very light weight program (only 2MB) and overall performance is very fast (more on performance down at disadvantage). 
- X and Y coordinate line follows the cursor most of the time, which helps user to draw more precisely.
- Offers fair amount of features for the size. Single circle button offers two features: Empty circle and Filled circle (as well as rectangles). 

Disadvantages:
-	Shortcuts do exist, but user must go to help menu to find out what the shortcuts are for each buttons. Would’ve been much better if the shortcuts were printed out on the bottom of the screen where it displays the name of the tool. 
-	I personally prefer the more modern looking UI. Looks like it’s ported from MS-DOS.
-	When resizing the window, screen goes completely white for some reason.
-	While zooming in, the program “freezes” and must wait for the program to stop scrolling. Similar behavior can be found while using the lasso tool.

Additional notes: 
-	Undo is limited to 20 times and I’m assuming it’s due to performance aspect of the program. This can be both pro and con.
-	Magnifying mode is either hit or miss depending on the person. Screen divides into two sections where one part shows the original and the other displays the magnified version of the image. 

-----
###Photoshop
#####Advantages:
Photoshop is an industry standard, used by artists from all fields (game development, marketing, etc.) and that knowledge is transferable when working with sprites. You get the familiarity of the color tools that Photoshop has (color shading, blending, gradients, etc.), many library of custom brushes, and file/layer management (export to gif, png, etc.). 
-  All tools are thoroughly tested by Adobe, if there are any bugs they should be patched relatively quickly.
-  Intuitive layout for a solid user experience. 
-  The layer management allows you to create as many layers as you want. You can organize those layers with folders and labels (name and color). 
- File management allows for an extensive amount of extension supports. 
- Grids and other smart layout functions that help you move your objects while staying aligned. 

#####Disadvantages:
With all these amazing tools, it might seem that Photoshop is the undisputed first option however, all of those tools come with a tradeoff. For one, if you don't already have prior knowledge of how to use Photoshop, the learning curve is a bit steeper than picking up a dedicated sprite creator and jumping into sprite creation. In addition, Photoshop as a sprite editor is a lot more memory intensive than other editors; there are a lot of tools in Photoshop that you don't need, so it is more bloated than necessary for a sprite editor. There is also the "small" caveat that Photoshop costs $10/month, whereas other sprite editors could be found for free. 
- Cost
- Steep learning curve
- Large (Appx. 1.78 gb) and has lots of other tools you may not need

#####Conclusion: 
In the end, whether or not you want to use Photoshop as a sprite comes down to what you value from your editor. If you want something with a lot of customizability and options and you are not worried about getting lost in it's features, Photoshop would be the perfect choice.

-----
###GIMP
GIMP is an open source alternative to Photoshop. Like Photoshop, it has a focus on general image editing.
GIMP has two windowing modes: 
- A single-window mode where the toolbar and dialogs can be docked and separate working images are giving their own tab in the editor
- A floating-window mode where the different working images, toolbar and dialog are inside resizable windows.

#####Advantages:
- GIMP is free and open source.
- GIMP supports brushes which can be exported or imported. The brush engine is powerful and allows customization of brushes.
- GIMP has floating dialogs which can be docked. These dialogs include things like a brush picker, layer window, and history.
- GIMP is scriptable and plugins are available.
- GIMP does have a playback dialog which previews the animation.
- A customizable grid can be displayed.
- Multiple views can look into a single file. Each view can have its own zoom, position and behavior (snapping, grid, etc).

#####Disadvantages:
- There isn't a concept of frames in GIMP. Animation is done by placing each "frame" on its own layer.
- Like Photoshop, GIMP can be overwhelming to a new user.
