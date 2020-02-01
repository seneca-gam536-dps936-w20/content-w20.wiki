## Due: on or before Feb 7, 2020 in class

## Starter files

* [lab3.max]( https://seneca-gam536-dps936-w20.github.io/content-w20/lab3.max)
* [unwraphelper.jpg](https://seneca-gam536-dps936-w20.github.io/content-w20/unwraphelper.jpg)
* [lab3b.max](https://seneca-gam536-dps936-w20.github.io/content-w20/lab3b.max) - if you are behind, this version has all the pieces properly proportioned and put together.  only the stamp packing is not yet completed

If you wish to use your train station from lab 2, you can do so... but only if your triangles no more than about 1000 triangles... if you are a bit above 1000 (10xx) thats probably ok... any higher, and you should start with the starter file.

## Setup:
* Create One Object (do this if you are using your own model and not the starter file)  If you are starting with your own model, you will need to attach the pieces of the model together.  Pick a piece of the model (something that is big and centred), right click context menu and choose attach, then click on the other pieces.  You can then click to attach all the other pieces.
* Convert the mesh to an editable mesh (in right click context menu).
* drag the unwraphelper.jpg file onto the model
* Apply the UVW Unwrap Modifier to your object
* Open the UV editor
* In the UV Editor, use marquee select technique to move all the pieces to left of stamp area
* change the background image (using drop down to top right) to the unwrap helper file


The UVW Unwrap modifier is a very complicated modifier.  It has its own selection roll out and its own separate editor.  You can open the UV editor by hitting the "Open UV Editor" button in the rollout
Within the UV editor, some of the common shortcut keys like ctrl-c, ctrl-v do NOT work as you expect.  You will need to pay attention to learn the details of how to use this modifier.

[video of above steps](https://youtu.be/mZnx0BqlYaw)

## Unwrap each surface

* select by poly all the faces you wish to unwrap... to start try the top surface of the platform.
* This piece is flat so probably easiest to apply flat projection
* use the vertical scale in the uv editor to fix the stretching (every number should be in a square, not a rectangle).  View in orthographic mode to be sure your camera is looking at surface at 90 degrees without depth.   Look for the surface to look like a bunch of numbered squares.  Check to make sure the numbers are not written backwards, if they are, flip the shape.  
* once you are happy move the piece to the right of the stamp

[video of above steps](https://youtu.be/SHlb3I6yFkg )

When there is nothing remaining to left of stamp, you are done this part of the lab

In class there will be demonstrations on how to do this more easily, some tips and tricks, as well as things to watch out for.



## Pack the stamp

* place all the pieces back inside the square area.
* objects that are the same can occupy the same space
* objects that are different must not be on top of each other.
* faces with details like writing need a lot more space than faces without even if they are smaller. For example the train platform is huge compared to a sign... but the sign will have more details and so it will need more space. However, to avoid bad pixellation, if a surface is large, you shouldn't make it too small in the stamp.

## Lab completion

Show me the stamp you created.




