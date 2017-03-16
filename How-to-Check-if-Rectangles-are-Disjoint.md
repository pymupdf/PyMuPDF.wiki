Algebraic functions of rectangle and points can be used to check inclusion of such objects. Questions like "Is rectangle R1 contained in rectangle R2?" or "Is point P outside or inside rectangle R?" can easily be answered.

For rectangles, points and matrices, the `list()` and `tuple()` functions will return sequences of the coordinates. Therefore:

`tuple(r1 & r2) == (0, 0, 0, 0)`

means that r1 and r2 are disjoint (have nothing in common). Rectangles need not be of same type (`IRect` or `Rect`). 

`tuple(r1 | r2) == tuple(r1)`

means that r2 is completely contained in r1. r2 can be any rectangle or a point in this case.