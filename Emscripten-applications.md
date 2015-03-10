Emscripten applications
=======================

> [Emscripten](https://github.com/kripken/emscripten) is an [LLVM](https://en.wikipedia.org/wiki/LLVM)-to-JavaScript compiler.
> It takes LLVM bitcode - which can be generated from C/C++, using `llvm-gcc` (DragonEgg) or `clang`,
> or any other language that can be converted into LLVM - and compiles that into JavaScript,
> which can be run on the web (or anywhere else JavaScript can run)

Emscripten can convert native programs into [optimized JavaScript](http://asmjs.org/).
This opens up new possibilities for MolView like real-time 3D structure generation
or client-side structural formula depiction. This page contains a collection of
libraries and ideas which could be implemented in MolView using Emscripten.

Helium
------
[Helium](http://www.moldb.net/helium.html) is a lightweight cheminformatics
toolkit written in C++. This toolkit could be used for 2D coordinate generation.
Helium also has some interesting features concerning SMILES, SMARTS and SMIRKS.
Helium has been [successfully](http://baoilleach.blogspot.nl/2015/02/cheminformaticsjs-helium.html)
converted to JavaScript.

3D coordinate generation
------------------------
In order to achieve 3D coordinate generation we have to use more advanced
libraries. Below is a list of Open-Source cheminformatics toolkits which support
3D coordinate generation and are still being maintained actively.

- [OpenBabel](https://github.com/openbabel/openbabel): written in C++ and
    [successfully](http://baoilleach.blogspot.nl/2015/02/cheminformaticsjs-open-babel.html) converted to JavaScript
- [RDKit](https://github.com/rdkit/rdkit): written in C++ and
    [successfully](http://baoilleach.blogspot.nl/2015/02/cheminformaticsjs-rdkit.html) converted to JavaScript

Fortran programs
----------------
A lot of scientific libraries are written in Fortran. In order to compile them
to JavaScript using Emscripten we will have to find a way to compile the Fortran
code into LLVM bitcode. This can be done using [DragonEgg](http://dragonegg.llvm.org/).
This method has not yet been tested though.
