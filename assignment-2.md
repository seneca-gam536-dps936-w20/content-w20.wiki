# Due: April 13

# Description

L-Systems (Lindenmayer Systems) is made up of an initial string that can be modified using a series of production rules that will expand the initial string along with a way to translate the string into a geometric structure. To create a shape using an L-System, you will therefore need the following:

1. A number of symbols that you will use to represent an some drawing instruction
2. An initial string made of symbols that you had defined earlier
3. A set of rewriting rules that will modify existing string using a set of rules
4. A drawing function that will take your string and draw the shape.

As an example here is a set of symbols and string replacement rules (from wikipedia):

```
    variables : A B
    constants : + −
    start  : A
    rules  : (A → B−A−B), (B → A+B+A)
    angle  : 60°
```
* the variables and constants are the allowed symbols in the string. These symbols dictate how we draw
* start is the initial string
* rules describe how to change the string. Each pass of string replacement will change every ```A``` to ```B-A-B``` and every ```B``` to ```A+B+A```
* angle define how much to turn by when we draw

In order to create an L-System, you need two things.  The first is a string substitution system:

### String substitution system:

```
fn substitute codeString
```
This function takes a string and applies the production rules to it's current contents.  For example if the codeString was "A", this function would change it to "B-A-B".  If the codeString was "B-A-B", it would change it to:
"A+B+A-B-A-B-A+B+A"
***

```
fn generate codeString numGenerations
```
This function applies the substitution rules numGeneration times to codeString


The second is a turtle and decoding system.

Create a Turtle object.
A turtle is an invisible cursor (you may wish to actually make it a visible one while you code to make it easier to debug though).

When a turtle is instantiated, the cursor should be placed at [0,0,0] with heading towards [0,0,1]
A turtle needs a function to handle each of the symbols in your L-System.  For example, if we were to implement the L-System described above, it would require the following functions:
* drawA() - describes what to do to handle symbol A
* drawB() - describes what to do to handle symbol B
* drawPlus() - describes what to do to handle the plus sign
* drawMinus() - describes what to do to handle the minus sign

***

Other than having a turtle, you need a function to process your string and tell your turtle what to draw:

```
fn draw codeString
```

More complicated L systems simply requires altering what it is that you need.

## Requirements and Grading:

* A 2D Lsystem - maximum grade is 55% for DPS936, 60% for GAM536.  The system must be different than the in class demo.
* A 3D LSystem - maximum grade of 100%

Your program must include the following:

* A Turtle object with draw functions for all symbols
* The following three functions:
```
fn generate codeString numGenerations
fn substitute codeString
fn draw codeString
```

## References:

* [The algorithmic Beauty of Plants](http://algorithmicbotany.org/papers/abop/abop.pdf)
