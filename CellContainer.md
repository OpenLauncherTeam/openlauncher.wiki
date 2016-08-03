This view does the magic. I looked through Google's launcher and saw their CellLayout, but it is hard to trace back what is happening there, so I create my own.

This view store the grid cell info as a Rect object, and position its child view according to its LayoutParams.

It also draw the grid when you needed it.