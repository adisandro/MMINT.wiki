To use MMINT, one can either build the sources or use the binary packages. The requirements must be met in both cases.

### Requirements

* Java 7
* Eclipse Modeling Tools, Luna Release (use `Help > Install New Software` to add the following components)
 * Graphical Modeling Framework (GMF) Tooling SDK
 * OCL Examples and Editors
 * Papyrus UML
 * Xtext SDK
 * Acceleo
 * (Required for Z3) Henshin SDK - Add the software site http://download.eclipse.org/modeling/emft/henshin/updates/release
 * (Required for Modelepedia ClassDiagram) ATL SDK
 * (Optional) Eugenia - Add the software site http://download.eclipse.org/epsilon/updates
 * (Optional) EMF Compare UML2 Integration
* (Optional) EMFtoCSP - Available at https://github.com/atlanmod/EMFtoCSP
* (Optional) Z3 SMT Solver - Available at http://z3.codeplex.com

### Sources

Building the sources is the recommended way to use MMINT at this time, with Git as version control system (http://git-scm.com/). To import the sources in your Eclipse workspace, use `File > Import` and then `Projects from Git` under the `Git` category. Then, right-click on any project and `Run As > Eclipse Application`.

The projects are under the [plugins](https://github.com/adisandro/MMINT/tree/master/plugins) directory: required ones under [Core](https://github.com/adisandro/MMINT/tree/master/plugins/Core), recommended under [Core-Types](https://github.com/adisandro/MMINT/tree/master/plugins/Core-Types), optional under [Types](https://github.com/adisandro/MMINT/tree/master/plugins/Types) and projects that deal with external tools under [External](https://github.com/adisandro/MMINT/tree/master/plugins/External). The [features](https://github.com/adisandro/MMINT/tree/master/features) directory contains the logical units of functionality, [tests](https://github.com/adisandro/MMINT/tree/master/tests) contains a suite for regression testing, [releng](https://github.com/adisandro/MMINT/tree/master/releng) contains the release engineering artifacts, and [examples](https://github.com/adisandro/MMINT/tree/master/examples) contains artifacts created through MMINT for various papers.

### Binary packages

Binary packages for MMINT are also available, but are generated only when the version number in the sources gets increased. First add http://www.cs.toronto.edu/~modelling/mmtf/updates to the list of software sites in Eclipse (`Help > Install New Software > Available Software Sites`). Then, look under the `Modeling` category and install `MMINT`. You can also install the `Z3` and `EMFToCSP` interfaces, and a selection of pre-packaged model types, relationship types and operators under the `Modelepedia` category.