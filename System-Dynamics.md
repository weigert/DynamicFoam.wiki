# Dynamic Foam

This page is a description of this dynamic system implemented in the code.

## Core Idea

The idea is to describe an "exotic medium" on which we play a "zero-player game".

The medium is a 2D region defined by a triangulation over a set of points. From this triangulation, we can define a "triangle center foam" by drawing vertices between the triangle centers of adjacent triangles. In principle, this foam can be determined by any choice of triangle centers. [Encyclopedia of Triangle Centers](https://faculty.evansville.edu/ck6/encyclopedia/etc.html)

*Example Triangulation:*

![Triangulation Example](https://github.com/weigert/DynamicFoam/blob/main/images/triangulation.png)

*Circumcenter Foam:*

![Circumcenter Foam](https://github.com/weigert/DynamicFoam/blob/main/images/circumcenter.png)

*Barycenter Foam:*

![Barycenter Foam](https://github.com/weigert/DynamicFoam/blob/main/images/barycenter.png)

*Incenter Foam:*

![Incenter Foam](https://github.com/weigert/DynamicFoam/blob/main/images/incenter.png)

Note that the circumcenter foam corresponds to a [voronoi tesselation](https://en.wikipedia.org/wiki/Voronoi_diagram) if the triangulation is the [delaunay triangulation[(https://en.wikipedia.org/wiki/Delaunay_triangulation) of a set of points in the plane (also called "dual graph").

The goal is to define a concept of flow along the vertices of the foam (i.e.: between triangles in the triangulation) which in turn influences the size of the cells in the foam (i.e.: the size of the triangles). This leads to a dynamic coupling which allows the paths of the flow and the structure of the foam to change in time. 

Depending on the definition of the flow rule and the coupling to the cell size, one gets different structural changes, oscillations and stability behavior.

### Flow Concept

To define a concept of flow, we determine two things:

- Origin of the flow
- Branching / propagation rule

#### Potential Flow
To define an origin of the flow, we could consider imposing a "potential" on vertices of the foam for which we can then define a rule through which the potential propagates. This could be considered a system like an electric potential resulting in current, or a pressure / mass type system driving flow / flux by gradient.

*Example Potential on Edges*:

![Potential on Edges](https://github.com/weigert/DynamicFoam/blob/main/images/potential.jpg)

There are a number of issues with an approach like this: 

- The potential intrinsically tries to equilibriate by any sensible propagation rule. The numerical system is dissipative, i.e. approaches a uniform potential steady-state.
- To avoid dissipation, we require the definition of potential *sinks* and *sources*. Defining these requires additional assumptions.
- The dynamic source and sink rule needs to be appropriately balanced to guarantee mass / energy conservation, imposing a constraint on a possible source / sink generation rule. This requires a global coupling or careful design with no real justification.
- An initial potential or initial sinks / sources need to be defined or the system won't "start". 

The only reason the system would not be dissipative would be due to numerical instability oscillations / insufficiently small time-steps.

An additional issue with this approach is that the motion of the foam intrinsically can lead to the creation and destruction of edges in a discontinuous manner. Defining a concept of potential conservation on a dynamic system like this is therefore *algorithmically complex* **and** *ill-defined*. 

This can be seen in the following animation:

![Animation of Moving Voronoi Cells](https://github.com/weigert/DynamicFoam/blob/main/images/foamgif.gif)

Example: If combining edges add their potential, and splitting edges distribute the potential evenly, this is again another dissipative system driving the system to approach a uniform potential distribution steady-state.

#### Uniform Potential Fluctuations

Instead of defining a potential-based flow, which requires storage of a potential state on an ill-defined set of foam edges, we can simply assume a uniform distribution of flow-driving potential along each vertex, which is "stateless". 

This has a number of advantages:

- Makes no additional assumptions about origins of potential sources and sinks
- Does not require an initial condition
- Does not struggle with storage of an ill-defined vertex potential state
- Does not require imposing of constraints on some potential source / sink system
- Allows the foam geometry to drive the flow more directly, cumulative flow is defined immediately for every geometry
- The system is never dissipative

By the branching rule we then "accumulate" flow along the vertices, corresponding to "the most likely path" that any flow would take should an arbitrary potential be imposed. This then corresponds to the intensity of the flow at that position, because any potential originating anywhere in the medium will end up at the accumulated position with a corresponding probability.

An animation of the accumulated flow paths, starting from the "zeroth" step to the "hundredth" step (by the branching rule described below).

![Animation of Accumulated Flow](https://github.com/weigert/DynamicFoam/blob/main/images/flowgif.gif)

#### Branching Rule

The branching rule is defined simply by the minimum angle of the flow. This can be easily computed by maximizing the dot-product between the normalized vector of the current position and the next two positions:

	//delaunator::Delaunator d;
	//Edge eA, eB;

	int tA = d.halfedges[eA]/3;							//Triangle A
	int tB = d.halfedges[eB]/3;							//Triangle B

	glm::vec2 dir = glm::normalize(centers[t1] - centers[t0]);
	glm::vec2 dirA = glm::normalize(centers[tA] - centers[t1]);
	glm::vec2 dirB = glm::normalize(centers[tB] - centers[t1]);

	//Direct Select
	if(glm::dot(dir, dirA) > glm::dot(dir, dirB)) pos = eA;
	else pos = eB;

Note that we use a delaunator-based half-edge structure to define the triangulation. [delaunator-cpp library](https://github.com/delfrrr/delaunator-cpp).

Alternatively it would be possible to accumulate by splitting the flow proportionally along the edges based on the angle, but this would require additional normalization of (perhaps) the dot-product between [0, 1] and would be significantly more complex (and thereby expensive) algorithmically, because this would correspond to a binary tree-descent of depth K for each of N nodes.

#### Foam Shape Coupling

With the cumulative flow at every vertex defined, the goal is to couple it back into the structure of the foam.

To do this, we observe the relationship between the triangulation geometry and the foam vertex geometry:

![Example Foam Structure](https://github.com/weigert/DynamicFoam/blob/main/images/foam.png)

We note that the foam vertices between triangles, connecting the centers of cells, are (almost) perpendicular to the triangle vertices themselves. We can therefore use the amount of flow to attract or repel the foam centers perpendicularly to the direction of flow, using the rate of flow.

This is done using an "equilibrium model" based approach, which means that the distance between cells is iterated via linearization around a theoretical steady-state at every time-step.

Note that the centers can be pulled on from all directions simultaneously, which leads to a size stabilization.

The define an attraction or repulsion rule as an equilibrium model, we simply use a discretized form of a continuous differential equation describing a linearized approach of the distance perpendicular to the flow `x` to a theoretical steady state `f(v)` with some rate `k`, where `v` is proportional the flow along a vertex:

	dx/dt = k(x-f(v))

*Note: The distance x can be visualized as the distance between points **B** and **D** in the graphic above.* 

This is discretized in time-steps using the simple forward-euler approach:

	x_{i+1} = x_{i} + dt*k(x_{i}-f(v_{i}))

giving us a linearized approach to the steady-state f(v).

We can define a repulsive rule by having the distance f(v) increase monotonically with the amount of flow, or an attractive rule by having the distance decrease monotonically with the flow. Alternatively, we can define f(v) to be constant / independent of the flow rate. 

The exact form of f(v) would theoretically be given by some other dynamic law set to steady-state, but without further assumptions we simply assume an increasing, decreasing or constant form.

Finally, we use this iterate the positions of the points defining our triangulation, which can then be recomputed and thus the foam "reconnects". The optimal paths of flow thus change, and the system's dynamics are defined.

## Visualization

The system was given an additional number of parameters to tune the simulation:

	Energy: The approach rate factor k. This leads to a more violent / fast approach towards the equilibrium distances, faster foam reconnection, etc.

	Criticality: The amount of steps that flow is accumulated for before it is considered negligible. This determines how to scale the flow
	along each vertex scales relative to the flow of other vertices. A high criticality means that f(v) scales more strongly for more flow,
	while a low criticality means that each vertex is considered more equal.

	Scale: Determines a scaling factor for f(v) in general, mainly scales the geometry of the visualization. Lowering the scale leads to a
	simultaneous shrinking of all vertices, i.e. the system becomes compressed, and the cells become more "round", while raising the scale
	makes the system "uncompressed" and therefore the system begins to expand, like a "balloon".

Additionally, all colors in the visualization can be adapted for your aesthetic choice.

Triangle areas can be colored according to their relative area. Coloring the foam cells themselves is not as trivial, particularly because only the circumcenter foam has the elegant rule of corresponding to the projection of conic intersections in 3D onto the 2D plane. For all other triangle center foams, computation of the foam regions is more computationally involved and requires defining polygons.

### Results

#### Existence of Periodic Orbits

We note that under this binary switch branching rule, we can define a concept of "periodic orbits". As "particles" move through the medium with a discrete number of possible points and directions, they will eventually reach a point and direction which they have accessed before. This necessitates the existence of "periodic orbits", which can have different structures.

#### Resemblance of Dynamic Reaction Diffusion Systems

Utilizing a constant dynamic rule, i.e. `f(v) = const.`, under allowing the foam to reconnect we observe that the patterns of the edges and the points strongly resembles reaction diffusion patterns.

#### Stable Chaos

The introduction of the linearized growth rule perpendicular to the directions of flow leads to chaotic but stable oscillations in the foam structure with distinctly recognizable features / patterns, without divergence! This is an interesting property of the dynamic system itself, and does not necessarily hold true for every possible coupling of the flow to the geometry. For instance, using the flow to "push away" cell centers at the end of the flow leads to immediate divergence of the system.

## Additional Comments

This is potentially extensible to 3D, but requires additional considerations. The 3D equivalent of a vertex between foam cells would be a plane, but there are also intersections of planes. 

- Would the flow be defined on the edges of the plane? What would that look like?
- Would the flow only be defined on vertices (i.e. plane intersections)? Why?

Additionally, there are questions about the coupling to the foam geometry:

- Would you define the foam as a set of points, use the delaunay-triangulation of simplices (i.e. 4D convex hull of a hyperparaboloid), then operate on the distances between points as your iterative rule?
- Alternatively use a laguerre tesselation (i.e. weighted voronoi tesselation), but this ignores directedness of flow relative to the center

Making this fast and scalable is very non-trivial.