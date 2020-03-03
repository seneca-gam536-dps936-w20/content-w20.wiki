## Due March 6

In this lab you will import your train station into unreal.

This involves the following steps:


Scaling your model:

* create a box in your scene that is 180 units tall, 60 units width/length.  This box represents a person.  You want to ensure that your model is appropriate for that person (minimum is 180).  180 units is about 6 foot.  
* In order not to feel like you are squished you want clearance above 180.  Draw a box that is 300 units in height... use it as a measuring stick... you want the clearance between platform and bottom of sign to be 300 units.
* drag the 300 unit tall box over your platform so bottom sits on the surface
* then scale up your entire train station until the box fits between platform and underside of sign... make sure you do this in your orthographic view port though, perspective can really mess this up.
* scaling should be uniform(don't just make it taller.
* once scaled, place your station so that it sits at the origin (bottom of station is at height 0)

Creating collision boxes

* our station is of a bit of an odd shape so we will want to define how collision works (ie what people can bump into and so on.  So the key to these collision boxes is that they are rough approximations of where characters can't go or where they will be able to stand.  To start with, do something simple... create a collision on the platform itself.  This can be done as two boxes one for the main platform, one for the piece that juts out.  The goal is to avoid concave shapes which is why we do it as two boxes instead of extrude.  Place each box so that the top of the box matches the top of the platform, the sides should hug the edges.
* Name your station and boxes.
   * Suppose the object that represents your train station is called "station"
   * for each collision box, name it: UCX_station_0x 
      * replace x with a number... so 1, 2, 3 etc.
      * name matters.  Thus our two would be called UCX_station_01 and UCX_station_02
      * you can add more if you want

Save an export:

* export as an fbx file, in geometry uncheck all
* then check smoothing group, triangulation, preserve edge orientation

You can now import it into unreal and place it into your game








