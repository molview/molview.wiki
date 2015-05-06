Roadmap
=======
I have many future plans for MolView! Not only do I want to implement new
features on top of the current features. I also want to create a whole
new architecture so everyone with a little knowledge about programming and a lot
of interest in chemistry can build add-ons and share them with others.
Feel free to contact <info@molview.org> if you have ideas you think should be
added to this page.

Next version
------------
The next major version of MolView, MolView 3, will will be entirely rewritten in
order to make MolView more sustainable and suitable for new features.
I'm currently working out a draft for this version: [[MolView3 draft|MolView3-draft]].

Features
--------
This section contains a list of features I want to add to MolView sometime soon.
These features will be added to the GitHub issue tracker and bundled using
milestones in order keep track of progress. All features in this list are
formulated as [User Stories](http://scrummethodology.com/scrum-user-stories/)
in order to describe their relevance.

+ **Common**
    + As a new user, *I want to follow a tour trough MolView* so that I can learn it fast
    + As an unexperienced user, *I want a ribbon toolbar* so that all tools can be found in one place easily
    + As an advanced user, *I want to edit local storage settings in the web UI* so that I can manage all settings
    + As a non-English user, *I want to use MolView in my primary language* so that I can understand it more quickly
    + As a user, *I want to export loaded data into a JMV file* so that I can easily save and share it
    + As a user, *I want to report issues in the web UI* so that they can be reviewed and solved
    + As a transparency fan, *I want to use Piwik for the website analytics* so that the stats can be published online
+ **Autocomplete**
    + As a user, *I want the autocomplete to recognize SMILES, InChi, InChiKey and molecular formulas*
    + As a frequent user, *I want to choose which databases are used for the autocomplete* so that I can personalize its behavior
    + As a protein explorer, *I want that the autocomplete knows more proteins* so that I can find them easier
    + As a non-English user, *I want to search in my own language* so that I can find molecules more easily
+ **Sketcher**
    + **Ring detection**
        + As a user, *I want that offset bonds are always rendered inside rings* so that rings look more clean
        + As a user, *I want that benzene rings can optionally be rendered using the circle notation* in order to be more distinguished
    + **Implicit hydrogen atoms**
        + As a user, *I want that implicit hydrogens are automatically hidden* so that the molecule looks more clean
        + As a user, *I want that implicit hydrogens are rendered using generated coordinates when skeletal display is disabled*
    + **Functional groups**
        + As a user, *I want to add entire functional groups* so that I can build molecules more easily
        + As a user, *I want FGs to be automatically displayed as single label* so that I can recognize them more easily
    + **Other subjects**
        + As a mobile user, *I want to use pinch-zoom* so that I can zoom in and out more easily
        + As a user, *I want that multi-select tools are usable together with other tools* so that I don't have to switch all the time
        + As a user, *I want that lone-pairs are drawn using dots* so that I can recognize them
        + As a user, *I want to draw monomers* so that I can view the corresponding polymer in 3D
        + As a user, *I want to draw hydrogen bonds using dashed lines* so that they can be included in the structural formula
        + As a user, *I want to copy an image from a 2D or 3D canvas using the right mouse button* so that I can paste it somewhere
        + As a user, *I want to export vector images* so that I can scale them later
        + As a teacher, *I want to embed the sketcher* so that I can challenge students to draw a certain molecule in it
+ **Model**
    + As a presenter, *I want the 3D model to rotate automatically* so that I can showcase the model
    + As a user, *I want to switch ligands, solvents, ions, chains, etc. in proteins on and off* so that I can explore the protein more easily
    + As a user, *I want to view all possible biological assemblies of a protein* so that I can explore them all
    + As a user, *I want to load PDB split entries* so that I can also view very large structures
    + As a user, *I want to change the crytal supercell size dynamically* so that I can explore more supercells
    + As a user, *I want to view crystal cells in the primary render engine* so that I can load them faster

Ideas
-----
Below is a list containing ideas for new MolView features which require more
research and have less priority. They would make MolView much more awesome though.

- [[Reaction dynamics|Reaction-dynamics]] platform
- Protein-ligand complexes 2D depiction like in [PoseView](http://poseview.zbh.uni-hamburg.de)
- Volumetric and mesh rendering of electron density maps
- Protein isosurface calculation and rendering
- HOMO/LUMO for small molecules
- OBJ and PovRay export + server-side PovRay rendering
- H-bonds and SS-bonds in 3D view for proteins
- Extensive spectra analysis tools
- Server-side thumbnail rendering
- Open dictionary of translated names for PubChem records
- Open MolView Lectures database
- Range search and permanently saving searches
- Google Drive Realtime implementation

Interesting datasets and databases
----------------------------------
Below is a list containing datasets and databases which should probably be
implented in MolView.

- [PDBe](http://www.ebi.ac.uk/pdbe/): PDB mirror which might be more suitable than RCSB
- [Smorf](http://www.smorf.nl/): crystal morphology data
- [MACiE](http://www.ebi.ac.uk/thornton-srv/databases/MACiE/): detailled enzyme reactions
- [ChemTube3D](http://www.chemtube3d.com/): collection of chemical simulations for educational purposes
- [ChemSpider](http://www.chemspider.com/): huge compound database with CIF and spectra data
- [Wikipathways](http://www.wikipathways.org/): open collection of biological pathways
- [ConSurfDB](http://bental.tau.ac.il/new_ConSurfDB/): evolutionary conservation profiles of PDB entries

Interesting libraries and technologies
--------------------------------------
Below is a list of interesting stuff which could be implemented in MolView.

- [[Emscripten|Emscripten-applications]]: LLVM-to-JavaScript compiler
- [Native Client](https://developer.chrome.com/native-client): runs C/C++ in browsers
- [JavaScript++](http://www.jspplang.org/): C++ like language which can be transcompiled into JavaScript
- [Lodash](https://lodash.com/): powerful utilities for better code
- [3Dmol.js](https://github.com/dkoes/3Dmol.js/): active GLmol fork
- [PV](http://github.com/biasmv/pv): beautiful protein viewer
- [NGL](https://github.com/arose/ngl): gorgeous protein viewer
- [Molecule Shapes](https://github.com/phetsims/molecule-shapes): interactive PhET simulation of lone-pairs
- [SpecTackle](https://bitbucket.org/sbeisken/specktackle/wiki/Home): charts for spectroscopy in life sciences
- [Presentation API](http://w3c.github.io/presentation-api/): present content on external displays
- [Web Manifest](https://w3c.github.io/manifest/): JSON manifest for web applications
- [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API): client-side SQL database
- [Electron](http://electron.atom.io/): build cross platform desktop apps with web technologies
- [CrossWalk](https://crosswalk-project.org/): Open-Source solution for distributing MolView as Android app
