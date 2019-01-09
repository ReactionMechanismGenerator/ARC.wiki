![ARC logo](https://github.com/ReactionMechanismGenerator/ARC/blob/master/logo/ARC-logo-small.jpg)

## What is ARC?
ARC - Automated Rate Calculator is a software written in Python for automating quantum electronic structure calculations and determination of thermoproperties and reaction rates.

ARC is currently in beta (under development), and features are constantly being added. For example, it performs quite well for thermoproperties determination, yet reaction rates haven't been implemented yet.

In it's current version, ARC is meant to be run on a computer that can SSH into server/s with ESS (electronic structure software). We do plan to eventually to make ARC compatible with running "locally" on a server.

ARC currently supports [Gaussian](http://gaussian.com/), [QChem](http://www.q-chem.com/), and [Molpro](https://www.molpro.net/), additional ESS support such as [NWChem](http://www.nwchem-sw.org/index.php/Main_Page) and [Orca](https://www.faccts.de/) is planned.

## What does ARC do?

Principally ARC takes 2D geometric representations of molecules (either xyz coordinates, [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system), [adjacency list](http://reactionmechanismgenerator.github.io/RMG-Py/reference/molecule/adjlist.html?highlight=adjacency%20list), or [RMG](https://rmg.mit.edu/)'s [Species](http://reactionmechanismgenerator.github.io/RMG-Py/reference/species/species.html#rmgpy.species.Species) / [Molecule](http://reactionmechanismgenerator.github.io/RMG-Py/reference/molecule/molecule.html#rmgpy.molecule.Molecule) objects) and does the following:
- Generates numerous 3D conformers using [RDKit](https://www.rdkit.org/) and [OpenBabel](http://openbabel.org/wiki/Main_Page) and rates them by energy using force fields.
- Optimizes the best conformers at a low level DFT
- Optimizes the lowest energy conformer at a high level DFT
- Calculates frequencies, single point energies and scans for rotors
- If a stable species has one or more imaginary frequencies ARC will perturb the geometry and search for a stable conformer. Alternatively, if a rotor scan shows that the initial geometry isn't the most stable conformation on the potential, ARC will change the respective dihedral angle and restart the jobs for the species.
- If any calculation fails ARC will apply its troubleshooting methods
- Calculate thermoproperties (enthalpy, entropy, heat capacity) using [Arkane](http://reactionmechanismgenerator.github.io/RMG-Py/users/arkane/introduction.html)
- Determine thermoproperties using RMG's database and generate parity plots for reality checks.

## How to install ARC?
Principally this GitHub repository should be cloned, and several packages including RMG must be installed.

See the [[Installation instructions|Installing-ARC]]

## How to use ARC?
Currently the best way to run ARC is from a [Jupyter notebook](https://jupyter.org/).

All the user should do is define the requires species / TSs, make the ARC object and execute it.

See the [ARC Demo](https://github.com/ReactionMechanismGenerator/ARC/blob/master/ipython/ARC%20Demo.ipynb) for example.

## Advanced features
In addition to the running instructions, advanced features worth looking at are available.

See [[Advanced features|Advanced-features]]

