## Objectives:

* Learn about the basic 3DS Max interface including
  * creation of basic shapes
  * modification of shape creation arguments
  * coordinates
  * view ports
  * move, scale, rotate tools
  * sub-object editing
  * basic modifiers
  * shortcut keys
  * sub-object editing 
  * modifiers

## Part 1

In this first part of the lab we will create a castle using various shapes



The castle is centred at the origin.

* The main building is a box, 60 units in length and width, 30 units tall, name this object **building**
* The tower at each corner is 60 units tall, 10 units radius. Towers are positioned so that they are centred at the corner of the main building.  Name each tower as towerPosition, where Position is two words.  The first is either Front or Back, while the second is either Left or Right.  Thus, the front right tower should be named "towerFrontRight"
* The roof of each tower is 15 units tall, 15 units radius.  Name each roof as roofPosition. The first is either Front or Back, while the second is either Left or Right.
* The drawbridge is a box, 30 units length, 15 units width, 3.5 units tall, rotated at 30 degrees.  Name this object "bridge"
* The land is a plane that is 150 units by 150units, centred at origin.  Name this plane "land"

The other parameters such as number of sides and number of segments can be gleaned by looking at the image in the orthographic viewports.



## Part 2

SubObject editing and Modifiers

In this part of the lab we will create a simple model of a plane.

### step 1:

create a shape a box that is 4 times as long as it is wide.  The height is the same as its width.  (it looks like a stick of butter).  The box needs to have 4 length segments:


### step 2:

* convert the shape into an editable poly.  select the edges as shown below and connect them.  Do the same to the other side of the plane (this is where the wings will come from)

### step 3:

* extrude the bottom rectangles on each side to form the wings


### step 4:

* raise the shown edge:

### step 5:

* extrude the shown face:




