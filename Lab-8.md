# Due 

Write the following function:

fn generateRail trackArray

This function accepts an array of strings where each string represents a different track piece for a rail system. Think of this like a model train set where pieces are attached to each other. This function will go through the trackArray, create, place and orient each piece such that the pieces are properly connected for your train to travel on smoothly.

The strings stored in the track array indicate what piece to generate next:

    "left": left turn (45 degrees)
    "right": right turn (45 degrees)
    "straight": straight rail piece

The exact size of each piece is dependent on the size of your train model. Everything from the turn radius to the width of rail separation should be done in a way that allows your train to smoothly travel over.

For each rail piece you must generate the rails as well as the wooden boards underneath the rails.

## Example 1:

suppose we have:
```
 theTrack = #("left","left","left","left","left", "left", "left", "left")
 generateRail theTrack
```
The above would generate a circular track composed of 8 "left" track pieces.

## Example 2:

```
 theTrack = #("straight", "straight","right","right","right","right","straight","straight","right", "right", "right", "right")
 generateRail theTrack
```
the above would generate an oval track