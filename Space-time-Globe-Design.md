# Design Overview
This is a short python 3 program written to aid my son in comprehension of special relativity as well as programming in python (my son has just completed year 3 of a double degree in physics and math).

The general idea is to draw a space-time globe like the one on [minutephysics](https://www.youtube.com/watch?v=Rh0pYtQG5wI). A space-time diagram with a small number of space-time events, that may be 'dragged' into different reference frames. That is, the globe can be 'rotated' to the a view from the perspective of any event. The program uses the mouse to drag, and has shortcut keys for events 1-3 reference frames.

The program is a single python 3 file with 3 classes:

* LorentzGraph
* Booster
* UserInput

## LorentzGraph
This class is responsible for transforming and drawing the coordinate system, events etc. It uses _matplotlib_ for plotting and for animation. Animation is only used for 'easing' between reference frames.

A few key remarks:
* **lorentz()** is the Lorentz transformation function.
* The plotted graphics are stored in various class variables ending with a _G_. 
* _eventsG_ stores the event lines and simultaneity lines.
* _meshG_ stores the big mesh showing the initial reference frame boosted to a given velocity.
* _infoG_ stores textual information.
* Animation is performed by changing the underlying plot data (set_data()) or in case of the mesh by changing the underlying vertices directly.
* **boostevent()** sets the boost to the reference frame of a given event.
* **init()** and **update()** are called by the standard animation loop near the end.
* The legend shows the events with numbers, names and their proper-time length.

## Booster
The Booster class is a simple class encapsulating the current _boost_ (velocity as a fraction of lightspeed) as well as easing into the various reference frames. Easing (gradually changing the graphics) is very useful for visually illustrating how the reference frame changes from one perspective to another.

## UserInput
This class encapsulates input from the mouse and the keyboard. The mouse may be used to drag the grid around thus changing the boost. The keys 1-3 are used to change the perspective to the corresponding event. "**'**", "**;**" and "**.**" are used to toggle on/off the **grid**, the **simultaneity** lines and the **proper-time** curves respectively.

## Body
The body of the script at the end is used to define the events and perform the animation. The events may be changed by simply entering new data in the _events = ..._ dictionary.

## Notes
* This program is glitchy when it comes to _matplotlib_'s standard zoom and pan functionality. I haven't looked into this yet.
* Some parts are not entirely _python_'istic, and have actual loops :-) This is only my second python program so bear with me.
* For more info on space-time and the associated formulas you can start with this [space-time wiki](https://en.wikipedia.org/wiki/Spacetime).






