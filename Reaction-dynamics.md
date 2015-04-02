Reaction dynamics
==================
Reaction dynamics are a very useful and interesting part of computational
chemistry. This page contains a collection of Open-Source software, databases
and ideas to bring reaction dynamics to MolView.

Software
--------
This list contains software libraries which might help computing reaction
dynamics simulations for MolView.

- **[MOPAC](http://openmopac.net/) (Fortran)**
    Semi-empirical quantum chemistry program which might be suitable to compile
    MACiE enzyme reactions ([Mol4D](http://www.cmbi.ru.nl/mol4d) uses MOPAC to
    compute simple organic reactions on the fly)
- **[NWChem](http://www.nwchem-sw.org/) (Fortran)**
    Computational chemistry tools aimed at parallel computing and high performance
- **[NAMD](http://www.ks.uiuc.edu/Research/namd/) (C)**
    Computational chemistry tools aimed at parallel computing and high performance,
    NAMD is apparently able to run an [Interactive Molecular Dynamics Simulation](http://www.ks.uiuc.edu/Research/vmd/imd/)
- **[GROMACS](http://www.gromacs.org/) (C)**
    Computational chemistry tools aimed at parallel computing and high performance,
    very active project compared to NWChem and NAMD
    ([GitHub repository](https://github.com/gromacs/gromacs))
- **[CP2K](http://www.cp2k.org/) (Fortran)**
    Toolkit for atomistic and molecular simulations
    ([GitHub repository](https://github.com/cp2k/cp2k))

Databases
---------
This list contains reaction dynamics trajectory databases. Currently the list
only includes molecular dynamics trajectories of macro-structures. It seems
not many reaction dynamics databases containing trajectories exist.

- **Molecular Dynamics Extended Library** ([MoDEL](http://mmb.pcb.ub.es/MoDEL/))
    Contains molecular dynamics trajectories of monomeric soluble macromolecules
- **Database of Macromolecular Movements** ([MolMovDB](http://molmovdb.org/))
    Contains trajectories of motions that occur in proteins and other macromolecules.
- **Membrane Proteins Database** ([MemProtDB](http://sbcb.bioch.ox.ac.uk/memprotmd/))
    Contains molecular dynamics trajectories displaying interactions between membrane proteins
    and lipids to study the self-assembly (folding) and stability of membrane proteins
- **Coarse Grained Database** ([CGDB](http://sbcb.bioch.ox.ac.uk/cgdb/))
    Appears to be a subset of MemProtDB
- **Outer Membrane Proteins Database** ([OMPDB](http://sbcb.bioch.ox.ac.uk/ompdb/))
    Appears to be a subset of MemProtDB
