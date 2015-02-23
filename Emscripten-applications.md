Emscripten applications
=======================

> [Emscripten](https://github.com/kripken/emscripten) is an [LLVM](https://en.wikipedia.org/wiki/LLVM)-to-JavaScript compiler.
> It takes LLVM bitcode - which can be generated from C/C++, using `llvm-gcc` (DragonEgg) or `clang`,
> or any other language that can be converted into LLVM - and compiles that into JavaScript,
> which can be run on the web (or anywhere else JavaScript can run)

In this page, we want to explore and test the possible applications of Emscripten
in MolView. We could for example use Emscripten to compile a customized version
of [Open Babel](http://openbabel.org/) into a JavaScript library so that we can
implement features like live 3D structure generation of organic molecules while
you are drawing them. Or very fast structural formula depiction to clean the
molecules in the sketcher.
