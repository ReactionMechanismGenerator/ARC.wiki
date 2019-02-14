### General
1. EStokTP
3. isomorphism check for final conformer
4. **read Arkane YAML file**
5. create RMG libraries at the end of the job
6. enable users to use self-made Atom Energy corrections for Arkane
7. freq scale factor by the user
8. Auto AEC & BAC (calc an entire experimental database on a certain level, then fit AEC and BAC)
9. output citations of all relevant external code used per species/rxn
10. save S2 and T1 in final project info file.
11. If S2 is high, use rohf (but then don't use SCF=QC in Gaussian for troubleshooting, use `USE=L506` instead: http://gaussian.com/scf/)
11. Add `lot_settings` for specifying software for each level of theory
15. TS: save a 3D fig for each guess method (and the best one), also visualization of the freq job - just the freq output
16. **restart is buggy: why is it re-running rotors?**
18. degeneracy factors review after Goldman's PR in Arkane
19. How to troubleshoot wrong number of imaginary frequencies in a TS? Just try a different guess?
21. We do need modelChemistry even for rates. Review this, maybe generate AEC if doesn't exist
22. Add an optional stability test to Gaussian jobs: http://gaussian.com/stable/
23. Limit the number of timed a job type is spawned per species
24. Get optical isomers and symmetry for TSs!
25. If a job took more than 5 days, increase the time request in the submit file and re-submit. Alternatively, give a larger time request depending on the molecule size.
26. Visualize the imaginary frequency of TSs
27. If opt job required troubleshooting, apply the same for the fine opt
28. Parse actual job times at the end of a run, output a time table for each Species/TS
29. Relax TS troubleshooting, check if diameter is now larger
30. If after 30 min no output file was generated on the server, resubmit job
31. Look at [MSTor](https://www.sciencedirect.com/science/article/pii/S0010465513001082?via%3Dihub) for conformer generation

### Rotors
1. Implement torsiondrive: https://github.com/lpwgroup/torsiondrive, https://pypi.org/project/torsiondrive/
12. If a rotor scan is lower than x kJ/mol, treat it as a FreeRotor. Use a FreeRotor below a max peak threshold instead of a HinderedRotor
22. How to DETERMINE rotors for a TS w/o 2D geometry?
23. It's not a rotor if one of the pivots is a `C#C`, e.g., in CC#C the CH3 group rotates, but the C-C doesn't
4. TS's and rotor scans: when does a rotor invalidate a TS? Determine which rotors to scan in a TS. Maybe everything 1st degree in distance from an atom that has a large displacement for the imaginary freq shouldn't be a pivotal atom. Determine which rotors break the TS and invalidate them.
5. Even if a rotor is invalidated, still change the dihedral if the initial conformer isn't the minimum.

### Thermo
1. Benchmark thermo (first solve FreeRotor)

### Reactions
1. IRC
2. GSM, FSM, SSM, AutoTST, QST2, kinbot, etc.
3. Barrierless
5. QChem FSM: http://www.q-chem.com/qchem-website/manual/qchem43_manual/sect-approx_hess.html
6. QChem IRC: http://www.q-chem.com/qchem-website/manual/qchem44_manual/sec-IRC.html
8. Auto-generate all H-abs conformational guesses for a TS using brute force
9. Report method successes and failures for TSs. `Species.ts_report`
10. NEB: https://www.scm.com/doc/Tutorials/ADF/Transition_State_with_ASE.html, https://wiki.fysik.dtu.dk/ase/ase/neb.html, https://wiki.fysik.dtu.dk/ase/tutorials/neb/idpp.html#idpp-tutorial

### PDep
1. Auto calc L-J coefficients using 1DMin

### ESS
1. MRCI (Automated Selection of Active Orbital Spaces: https://pubs.acs.org/doi/10.1021/acs.jctc.6b00156)
2. check and report spin contamination (in molpro, this is in the output.log file(!) as "Spin contamination <S**2-Sz**2-Sz>     0.00000000")
3. check and report T1 and leading C1 coefficient if MRCI is run
4. Add Orca, [TeraChem](https://mtzweb.stanford.edu/research/quantum-chemistry-gpus), psi4, Torsion-drive
5. For BAC, use NBO to determine most representative resonance structure
6. Memory trsh in molpro is incorrect: need to add the request diff, not reset it to the requested value. Division by 2?
7. Implement Mark Payne's suggestion of first running freq and reading the Hess before optimizing a TS in QChem
8. Certain functionals in QChem don't have parallelization of Hessians, so freq jobs are slow. We might be able to speed it up using `IDERIV` set to ` (instead of 2)

### Servers
1. **Run locally** (on a server), and remove `ssh` from `settings`
2. trsh rmg server
3. job arrays (Colin\Brian)
4. How to use Job Arrays: https://arc-ts.umich.edu/software/torque/job-arrays/
5. Solve Eqw status on server: `qmod -cj jobid` if `Eqw` is detected (first wait 30 sec)

### Database
1. Also store a set for fitting AEC and BEC
2. mongodb (https://github.com/PACChem/QTC/blob/master/qtc/dbtools.py)
3. see https://pubs.acs.org/doi/abs/10.1021/acs.jpca.5b05448, https://pubs.acs.org/doi/abs/10.1021/jp511403a
4. GDB: http://gdb.unibe.ch/downloads/, https://datarepository.wolframcloud.com/resources/GDB9-Database
5. BigQuery, https://en.wikipedia.org/wiki/BigQuery
6. pandas can be used for JSON and SQL: https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html

### Nice-to-have
1. Move the species yml file generated by Arkane to the species directory and delete the ArkaneSpecies folder

### Add a functional iPy notebook test