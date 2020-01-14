## Objectives:

* Reduce the number of triangles in a model

## Starter file

* [lab2.max](https://seneca-gam536-dps936-w20.github.io/content-w20/lab2.max)

## Triangle reduction

The amount of resources necessary to render a scene depends on how complex the scene is.  One measurement of this complexity is the number of triangles used to create the objects within a scene. In this lab you are given a model of a train station.  Your job is to reduce the number of triangles in that scene.  This can be done by a variety of methods:

* removing hidden faces
* making objects less round (it is important that something that is round is still roundish... it shouldn't become a square or triangular prism
* remove unneeded vertices and re-create edges

During the triangle reduction process it is very important to keep the following in mind:
you cannot fundmentally change the shape entirely.. for example, the lamp is tapered.  You can't just make it a cylinder the taper must still exist... but it can be less round.

Reduce to the number of triangles to no more than 1800 triangles.  
