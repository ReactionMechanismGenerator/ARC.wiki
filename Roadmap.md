### General
1. mongodb (https://github.com/PACChem/QTC/blob/master/qtc/dbtools.py)
5. EStokTP
13. isomorphism check for final conformer
14. YAML (dump & read ARCSpecies)
17. create RMG libraries at the end of the job
18. enable users to use self-made Atom Energy corrections for Arkane
19. Auto AEC & BAC (calc an entire experimental database on a certain level, then fit AEC and BAC)
20. freq scale factor by the user
21. Add a restart feature using YAML
22. **Don't crush ARC if a species fails**
26. **Organize project output folder**: each species should have a visualization file, its YAML, a .xyz file, an image, also add a general Arkane suppInfo file
28. output citations of all relevant external code used per species/rxn
29. YAML recipes for level of theories
30. Another plotting form (3D xyz) instead of 3Dmol if it fails or for TSs
31. Warn and troubleshoot if the output of a job hasn't advanced for an hour. But don't troubleshoot the same job again, since it might actually be very intensive.
32. Save existing log file as old, start a new log file for each run
33. Don't overwrite the restart file, save it if it exists from previous runs
34. Species.charge default value of 0
35. if mol/smiles/adjlist is give, determine multiplicity automatically; guess 1/2 for xyz
36. Organize project name in yaml and running directory of input file conflict...

### Thermo
1. Benchmark thermo
2. Ad BAC dict to species arkane input file

### Reactions
1. Reactions, with provided TS xyz guess at first (inc. IRC)
2. GSM, FSM, SSM, AutoTST, QST2, kinbot, etc.
3. Barrierless
4. TS's and rotor scans: when does a rotor invalidate a TS? Determine which rotors to scan in a TS. Mayme everything 1st degree in distance from an atom that has a large displacement for the imaginary freq shouldn't be a pivotal atom
5. QChem FSM: http://www.q-chem.com/qchem-website/manual/qchem43_manual/sect-approx_hess.html
6. QChem IRC: http://www.q-chem.com/qchem-website/manual/qchem44_manual/sec-IRC.html
7. Ability to input several xyz guesses for a TS

### PDep
1. Auto calc L-J coefficients using 1DMin

### ESS
1. MRCI (Automated Selection of Active Orbital Spaces: https://pubs.acs.org/doi/10.1021/acs.jctc.6b00156)
2. check and report spin contamination (in molpro, this is in the output.log file(!) as "Spin contamination <S**2-Sz**2-Sz>     0.00000000")
3. check and report T1 and leading C1 coefficient if MRCI is run
4. Add NWChem and Orca
5. For BAC, use NBO to determine most representative resonance structure

### Servers
1. **Run locally** (on a server)
9. trsh rmg server
10. job list (Colin)
24. Solve Eqw status on server

### Add a functional iPy notebook test