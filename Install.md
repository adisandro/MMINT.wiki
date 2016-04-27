The preferred way of using MMINT is by installing the binary packages. Alternatively, one can download and build the sources. Please take a look at the software requirements section below to check that your system can run MMINT (binary packages will automatically take care of Eclipse dependencies).

### Binary packages

Binary packages for MMINT are automatically created at each release. First add https://www.cs.toronto.edu/~adisandro/mmint/release to the list of software sites in Eclipse (`Help > Install New Software > Available Software Sites`). Then, look under the `Modeling` category and install `MMINT`.

You can also install `MU-MMINT` (a version of MMINT that supports design uncertainty using the MAVO framework), the `Z3` and `EMFToCSP` interfaces, and a selection of pre-packaged model types, relationship types and operators under the `Modelepedia` category. Remember to add the additional software sites that are required for the components you are installing, as highlighted in the software requirements section below, and Eclipse will take care of the dependencies.

Binary packages for the current development version of MMINT are similarly available using the software site https://www.cs.toronto.edu/~adisandro/mmint/develop.

### Sources

Building the sources requires using Git as version control system (http://git-scm.com/). To import the sources in your Eclipse workspace, use `File > Import` and then `Projects from Git` under the `Git` category. Then, right-click on any project and `Run As > Eclipse Application`.

The projects are under the [plugins](https://github.com/adisandro/MMINT/tree/master/plugins) directory: required projects under [Core](https://github.com/adisandro/MMINT/tree/master/plugins/Core), projects that significantly extend functionality under [Core-Extensions](https://github.com/adisandro/MMINT/tree/master/plugins/Core-Extensions), optional and domain specific projects under [Types](https://github.com/adisandro/MMINT/tree/master/plugins/Types) and projects that deal with external tools under [External](https://github.com/adisandro/MMINT/tree/master/plugins/External). The [features](https://github.com/adisandro/MMINT/tree/master/features) directory contains the logical units of functionality, [tests](https://github.com/adisandro/MMINT/tree/master/tests) contains a suite for regression testing, [releng](https://github.com/adisandro/MMINT/tree/master/releng) contains the release engineering code, and [examples](https://github.com/adisandro/MMINT/tree/master/examples) contains artifacts created with MMINT for various papers.

Maven and Tycho are used for build automation tasks. Importing the sources in Eclipse will show errors unless `m2e - Maven Integration for Eclipse` is installed. Those errors can be otherwise ignored, they just affect the build automation phase.

### Software Requirements

Optional requirements are marked with (Optional). Requirements marked with (Required for ...) are optional except for the specified component.

* Java 8
* Eclipse Modeling Tools, Mars Release (use `Help > Install New Software` to add the following components)
 * Graphical Modeling Framework (GMF) Tooling SDK
 * Graphical Modeling Framework (GMF) Tooling - Xtend2 Support
 * Xtend IDE
 * Papyrus UML
 * Acceleo
 * (Required for MU-MMINT and Z3) Henshin SDK -> Add the software site http://download.eclipse.org/modeling/emft/henshin/updates/release
 * (Required for Modelepedia ClassDiagram) ATL SDK - ATL Transformation Language SDK
 * (Optional) Eugenia -> Add the software site http://download.eclipse.org/epsilon/updates
* (Required for MU-MMINT and Z3) Z3 SMT Solver -> Available at https://github.com/Z3Prover/z3
* (Optional) EMFtoCSP -> Available at https://github.com/SOM-Research/EMFtoCSP

### Z3 SMT Solver

The Z3 SMT Solver is required by `MU-MMINT` and `Z3`. Sources are available at https://github.com/Z3Prover/z3 and binary packages at https://github.com/Z3Prover/z3/releases. Z3 system libraries in Linux (files libz3.so and libz3java.so under the /bin directory) must either be copied in a standard library path (e.g. /usr/lib), or their location added to the LD_LIBRARY_PATH environment variable. The location of Z3 system libraries in Windows (the /bin directory) must be added to the PATH environment variable.