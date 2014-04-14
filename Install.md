To use MMINT, one can either build from the sources or use the binary packages. The requirements must be met in both cases.

### Requirements

Being a model management workbench, MMINT uses many components from the Eclipse Modeling Project:
* Java 7
* Eclipse Modeling Tools, Kepler Release
 * Graphical Modeling Framework (GMF) Tooling SDK
 * OCL Examples and Editors
 * Papyrus UML
 * Xtext SDK
 * Acceleo
 * Henshin SDK - Add the software site http://download.eclipse.org/modeling/emft/henshin/updates/release
 * (Required for Modelepedia ClassDiagram) ATL SDK
 * (Optional) Eugenia - Add the software site http://download.eclipse.org/epsilon/updates
 * (Optional) EMF Compare UML2 Integration
* (Optional) EMFtoCSP - Redistributed by us or available at https://code.google.com/a/eclipselabs.org/p/emftocsp/
* (Optional) Z3 SMT Solver - Available at http://z3.codeplex.com

### Sources

To import the sources in your Eclipse workspace, use `File > Import` and then `Projects from Git` under the `Git` category. Then, right-click on any project and `Run As > Eclipse Application`.

Required projects are under the [Core](https://github.com/adisandro/MMINT/tree/master/Core) directory, recommended under [Core-Types](https://github.com/adisandro/MMINT/tree/master/Core-Types), optional under [Types](https://github.com/adisandro/MMINT/tree/master/Types) and external redistributed projects under [External](https://github.com/adisandro/MMINT/tree/master/External). The [Instances](https://github.com/adisandro/MMINT/tree/master/Instances) directory contains artifacts created through MMINT for various papers, and [Tests](https://github.com/adisandro/MMINT/tree/master/Tests) contains a suite for regression testing.

### Binary packages

Binary packages for MMINT are also available, but get created only when the version number in the sources is increased. First add http://www.cs.toronto.edu/~modelling/mmtf/updates to the list of software sites in Eclipse (`Help > Install New Software > Available Software Sites`). Then, look under the `Modeling` category and install `MMINT`. You can also install the `EMFToCSP tool` checker, and a selection of pre-packaged model types, relationship types and operators under the `Modelepedia` category.