# Dynamic Foam

This page is a description of this dynamic system implemented in the code.

## Core Idea

The idea is to describe an "exotic medium" on which we play a "zero-player game".

The medium is a 2D region defined by a triangulation over a set of points. From this triangulation, we can define a "triangle center foam" by drawing vertices between the triangle centers of adjacent triangles. In principle, this foam can be determined by any choice of triangle centers.

![Triangulation Example](https://github.com/weigert/DynamicFoam/blob/main/images/triangulation.png)

![Circumcenter Foam](https://github.com/weigert/DynamicFoam/blob/main/images/circumcenter.png)

![Barycenter Foam](https://github.com/weigert/DynamicFoam/blob/main/images/barycenter.png)

![Incenter Foam](https://github.com/weigert/DynamicFoam/blob/main/images/incenter.png)

The goal is to define a concept of flow along the vertices of the foam (i.e.: between triangles in the triangulation) which in turn influences the size of the cells in the foam (i.e.: the size of the triangles). This leads to a dynamic coupling which allows the paths of the flow and the structure of the foam to change in time. 

Depending on the definition of the flow rule and the coupling to the cell size, one gets different structural changes, oscillations and stability behavior.

## Implementation


### Dynamics

### Initial Condition

## Visualization

## Additional Comments

This is potentially extendable to 3D.