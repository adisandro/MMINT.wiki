There are 3 basic entities in MMTF:
* **model** types/instances (orange/yellow rectangles);
* **relationship** types/instances (blue/grey rounded rectangles and blue arrows);
* **operator**s (green ellipses).

A model type is defined by a metamodel and represents a "language" (either domain specific or general purpose), e.g. the class diagrams. A relationship type can be either binary or n-ary and represents a mapping among model types, using type endpoints (which show the roles each model type has in the relationship type). An operator represents a function whose inputs and outputs are defined in terms of model and relationship types, e.g. a model transformation.

Model types, relationship types and operators define the type system of MMTF.

<br>![Types](https://raw.github.com/adisandro/MMTF/master/Instances/Wiki/images/Overview/types.png)<br>

Model and relationship instances are created and typed through MMTF, just like the variables in a programming language. There is no artifact to show operators at the instance level, they are simply invoked on a number of inputs and produce a number of outputs.

<br>![Instances](https://raw.github.com/adisandro/MMTF/master/Instances/Wiki/images/Overview/instances.png)

[[&lt; prev|Tutorial:-Basics]] | [[index|Tutorials]] | [[next &gt;|Tutorial:-MID]]