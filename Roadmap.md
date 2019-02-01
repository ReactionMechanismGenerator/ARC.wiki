### General
1. mongodb (https://github.com/PACChem/QTC/blob/master/qtc/dbtools.py)
2. EStokTP
3. isomorphism check for final conformer
4. **read Arkane YAML file**
5. create RMG libraries at the end of the job
6. enable users to use self-made Atom Energy corrections for Arkane
8. freq scale factor by the user
7. Auto AEC & BAC (calc an entire experimental database on a certain level, then fit AEC and BAC)
8. output citations of all relevant external code used per species/rxn
9. Plot TS in ASE
10. save S2 and T1 in final project info file.
11. Add `lot_settings` for specifying software for each level of theory
12. If a rotor scan is lower than x kJ/mol, treat it as a FreeRotor
13. Determine which rotors break the TS and invalidate them
14. Use a FreeRotor below a max peak threshold instead of a HinderedRotor
15. TS: save a 3D fig for each guess method (and the best one), also visualization of the freq job - just the freq output
16. restart is buggy: why is it re-running rotors?
17. Plot TSs using ASE (https://wiki.fysik.dtu.dk/ase/ase/io/io.html#module-ase.io, geometry_generation_demonstration.ipynb in AutoTST)
18. degeneracy factors review after Goldman's PR in Arkane
19. How to troubleshoot wrong number of imaginary frequencies in a TS? Just try a different guess?
20. Add ARC's approach for H Abstraction TS guesses
21. We do need modelChemistry even for rates. Review this, maybe generate AEC if doesn't exist
22. How to DETERMINE rotors for a TS w/o 2D geometry?
23. It's not a rotor if two of the pivots are `C#C`, e.g., in CC#C the CH3 group rotates, but the C-C doesn't

### Thermo
1. Benchmark thermo

### Reactions
1. Reactions, with provided TS xyz guess at first (inc. IRC)
2. GSM, FSM, SSM, AutoTST, QST2, kinbot, etc.
3. Barrierless
4. TS's and rotor scans: when does a rotor invalidate a TS? Determine which rotors to scan in a TS. Mayme everything 1st degree in distance from an atom that has a large displacement for the imaginary freq shouldn't be a pivotal atom
5. QChem FSM: http://www.q-chem.com/qchem-website/manual/qchem43_manual/sect-approx_hess.html
6. QChem IRC: http://www.q-chem.com/qchem-website/manual/qchem44_manual/sec-IRC.html
8. Auto-generate all H-abs conformational guesses for a TS using brute force
9. Report method successes and failures for TSs
10. NEB: https://www.scm.com/doc/Tutorials/ADF/Transition_State_with_ASE.html, https://wiki.fysik.dtu.dk/ase/ase/neb.html, https://wiki.fysik.dtu.dk/ase/tutorials/neb/idpp.html#idpp-tutorial

### PDep
1. Auto calc L-J coefficients using 1DMin

### ESS
1. MRCI (Automated Selection of Active Orbital Spaces: https://pubs.acs.org/doi/10.1021/acs.jctc.6b00156)
2. check and report spin contamination (in molpro, this is in the output.log file(!) as "Spin contamination <S**2-Sz**2-Sz>     0.00000000")
3. check and report T1 and leading C1 coefficient if MRCI is run
4. Add NWChem, Orca, psi4, Torsion-drive
5. For BAC, use NBO to determine most representative resonance structure
6. Memory trsh in molpro is incorrect: need to add the request diff, not reset it to the requested value. Division by 2?

### Servers
1. **Run locally** (on a server)
9. trsh rmg server
10. job list (Colin)
24. Solve Eqw status on server

### Add a functional iPy notebook test