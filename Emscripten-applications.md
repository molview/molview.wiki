Emscripten applications
=======================

[Emscripten](http://emscripten.org) is an LLVM-based project that compiles
C and C++ into highly-optimizable JavaScript in [asm.js](http://asmjs.org/) format.
This lets you run C and C++ on the web at near-native speed, without plugins.

Emscripten opens up new possibilities for MolView like real-time 3D structure generation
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
In order to achieve 3D coordinate generation you have to use more advanced
libraries. Below is a list of Open-Source cheminformatics toolkits which support
3D coordinate generation and are still being maintained actively.

- [OpenBabel](https://github.com/openbabel/openbabel): written in C++ and
    [successfully](http://baoilleach.blogspot.nl/2015/02/cheminformaticsjs-open-babel.html) converted to JavaScript
- [RDKit](https://github.com/rdkit/rdkit): written in C++ and
    [successfully](http://baoilleach.blogspot.nl/2015/02/cheminformaticsjs-rdkit.html) converted to JavaScript

Fortran programs
----------------
A lot of scientific libraries are [written in Fortran](http://arstechnica.com/science/2014/05/scientific-computings-future-can-any-coding-language-top-a-1950s-behemoth/).
In order to compile them to JavaScript using Emscripten you will have to find
a way to compile the Fortran code into LLVM bitcode. This can be done using
[DragonEgg](http://dragonegg.llvm.org/).

**Related resources**
- Emscripten issue [#998](https://github.com/kripken/emscripten/issues/998) *Fortran support*
- Google Groups [discussion](https://groups.google.com/forum/#!topic/emscripten-discuss/isZ-Z_58ypE) *Fortran compilation*
- Unofficial compiler helper script: [emfortran](https://github.com/zmaril/emscripten/blob/91f9e20887badcf48abda7eeec7c69e275e50195/emfortran)
