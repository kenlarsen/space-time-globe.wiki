Welcome to the **space-time-globe** wiki!

# space-time-globe

**An interactive space-time globe written in Python**

## Description

The space-time globe is an idea that I initially saw on [minutephysics](https://www.youtube.com/watch?v=Rh0pYtQG5wI).
This globe is such an intuitive and downright revolutionary way to present special relativity. The **Lorentz transformation** comes to life and is far easier to understand and play with than using pure maths.

This initial version is not refined in terms of user interaction, but does the trick of showing the basics. It draws a _space-time diagram_ with the _time cone_ and a set of _proper time_ curves for s=1,2,3,4,... A number of _events_ defined in the program are shown with different colors. Each points _simultaneity lines_ are shown with dotted lines in the same color as the event. The _legend_ shows the events and their length in proper time.

There is only one python file: **SpaceTimeGlobe.py**, which will run and present the graphics (using _python3_). Events are entered directly in the program near the end where the '_events = ..._' statement is located. The **mouse** is used to drag the whole scenario around and change the reference frame. The **keys 1-3** may be used to change directly to the perspective of events 1-3. The **' key** may be used to toggle on/off the grid (mesh). The **; key** toggles on/off the simultaneity lines. The **. key** toggles on/off the proper time lines.

That's it for now. The default scenario shows a variant of the **Twin Paradox**.

![Twin Paradox](https://github.com/kenlarsen/space-time-globe/blob/master/twin-paradox.png)
