### Features to be added:

1. mongodb (https://github.com/PACChem/QTC/blob/master/qtc/dbtools.py)
3. Reactions, with provided TS xyz guess at first (inc. IRC)
4. GSM, FSM, SSM, AutoTST, QST2, kinbot, etc.
5. EStokTP
6. MRCI (Automated Selection of Active Orbital Spaces: https://pubs.acs.org/doi/10.1021/acs.jctc.6b00156)
8. **Run locally** (on a server)
9. trsh rmg server
10. job list (Colin)
11. check and report spin contamination (in molpro, this is in the output.log file(!) as "Spin contamination <S**2-Sz**2-Sz>     0.00000000")
12. check and report T1 and leading C1 coefficient if MRCI is run
13. isomorphism check for final conformer
14. **Output H298 and S298 for RMG's best estimate and plot for each species**
15. **YAML**
16. Benchmark thermo
17. create RMG libraries at the end of the job
18. enable users to use self-made Atom Energy corrections for Arkane
19. Auto AEC (calc an entire bd on a certain level, then fit AEC)
20. freq scale factor by the user
21. Add a restart feature
22. **Don't crush ARC if a species fails**
23. TS's and rotor scans: when does a rotor invalidate a TS?
24. **Solve Eqw status on server**
25. Optional: don't use a rotor above a certain barrier height (10 kcal/mol by default)
26. **Organize project output folder**: each species should have a visualization file, its YAML, a .xyz file, an image, also add a general Arkane suppInfo file
27. Auto calc L-J coefficients using 1DMin
28. output citations of all relevant external code used per species/rxn
29. test external symmetry and optical isomers (RDkit has 'FindMolChiralCenters' and rdkit.Chem.rdmolops.AssignAtomChiralTagsFromStructure, rdkit.Chem.rdmolops.AssignStereochemistry)
30. Add NWChem and Orca support
31. Clean ssh.py from pahros & rmg, leave only server_soft

### Add Unit tests
symmetry, optical isomers, vibrational displacements for neg freq, change dihedral, 

### Add a functional iPy notebook test




