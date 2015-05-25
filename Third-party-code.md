Third-party code
================
This document contains information about third-party code used to create MolView.

| Library           | Language   | License      |
| ------------------|------------|--------------|
| [Ketcher]         | JavaScript | AGPL3        |
| [ChemDoodleWeb]   | JavaScript | GPL3         |
| [JSmol]           | JavaScript | LGPL3        |
| [GLmol]           | JavaScript | MIT or LGPL3 |
| [Three.js]        | JavaScript | MIT          |
| [jQuery]          | JavaScript | MIT          |
| [jQuery Hotkeys]  | JavaScript | MIT or GPL2  |
| [FileSaver.js]    | JavaScript | MIT          |
| [Blob.js]         | JavaScript | MIT          |
| [PeriodicalTable] | JavaScript | none         |
| [MobileDetect]    | PHP        | MIT          |
| [Parsedown]       | PHP        | MIT          |

[Ketcher]: https://github.com/ggasoftware/ketcher
[ChemDoodleWeb]: http://web.chemdoodle.com/
[JSmol]: http://jmol.sourceforge.net/
[GLmol]: https://github.com/biochem-fan/GLmol
[Three.js]: https://github.com/mrdoob/three.js
[jQuery]: http://jquery.com/
[jQuery Hotkeys]: https://github.com/jeresig/jquery.hotkeys
[FileSaver.js]: https://github.com/eligrey/FileSaver.js
[Blob.js]: https://github.com/eligrey/Blob.js
[PeriodicalTable]: https://github.com/diniska/chemistry
[MobileDetect]: https://github.com/serbanghita/Mobile-Detect/
[Parsedown]: https://github.com/erusev/parsedown

Notes
-----
### Ketcher
I stripped the *chem* module from Ketcher in order to use it for reading and
writing chemical table files and generating SMILES in MolPad.

### GLmol
The GLmol source in MolView is forked from GLmol v0.47 and contains a number of
modifications which are mainly focused on code refactoring.

### Build tools
Apart from the JavaScript and PHP libraries which were used to create MolView,
there are also a couple of programs which are required to transform all source
files into a useful program. These programs are listed below.
- [Grunt](http://gruntjs.com/)
- [Bower](http://bower.io/)
- [ImageMagick](http://www.imagemagick.org/)
- [Inkscape](https://inkscape.org)
