The basic entities in MMTF are:
* **model** types/instances (yellow rectangles);
* **relationship** types/instances (blue/grey rounded rectangles);
* **operator**s (green ellipses).

![Types](https://raw.github.com/adisandro/MMTF/master/Instances/Wiki/images/types.png)

A model type is defined by a metamodel and represents a "language" (either domain specific or general purpose), e.g. the class diagrams. A relationship type represents a connection among model types, using type endpoints (which show the roles each model type has in the relationship type). An operator represents a function whose inputs and outputs are defined in terms of model and relationship types, e.g. a model transformation.

Model types, relationship types and operators define the type system of MMTF.

![Instances](https://raw.github.com/adisandro/MMTF/master/Instances/Wiki/images/instances.png)

Model and relationship instances are created through MMTF and are typed, just like variables in a programming language. There is no artifact to show operators at the instance level, they are simply invoked on a number of inputs and produce a number of outputs.

[[&lt; prev|Tutorials]] | [[index|Tutorials]] | [[next &gt;|Tutorial:-MID]]