To use MMTF, one can either import the sources in the Eclipse workspace (`File > Import` and then `Existing Projects into Workspace` under the `General` category or `Projects from Git` under the `Git` category), then right-click on any project and `Run As > Eclipse Application`, or use the binary packages. The requirements must be met in both cases.

### Requirements

Being a model management framework, MMTF uses many components from the Eclipse Modeling Project:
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
* (Optional) Z3 SMT Solver - http://z3.codeplex.com

### Binary packages

Binary packages for MMTF are also available, but they are created only when the version number in the sources gets increased. First add http://www.cs.toronto.edu/~modelling/mmtf/updates to the list of software sites in Eclipse (`Help > Install New Software > Available Software Sites`). Then, look under the `Modeling` category and install `MMTF`. You can also install a selection of pre-packaged model types, relationship types and operators under the `Modelepedia` category.