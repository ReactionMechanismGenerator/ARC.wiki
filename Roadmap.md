### General
1. output citations of all relevant external code used per species/rxn
2. When terminating, report for each species which job out of the requested ones in job_types failed, or if everything passed, and whether thermo was calculated.
7. save S2 and T1 in the final project info file.
8. If S2 is high, use rohf (but then don't use SCF=QC in Gaussian for troubleshooting, use `USE=L506` instead: http://gaussian.com/scf/)
10. How to troubleshoot a wrong number of imaginary frequencies in a TS? Just try a different guess?
12. Add an optional stability test to Gaussian jobs: http://gaussian.com/stable/
13. Limit the number of times a job type is spawned per species
15. Visualize the imaginary frequency of TSs
16. If an opt job required troubleshooting, apply the same trsh for the fine opt
18. Relax TS troubleshooting, check if diameter is now larger
21. delete species_dictionary in Processor __init__, otherwise, it appends and creates dups
22. Arkane YAML: calculated freqs (not only projected), author, reviewer, Z-mat, rotors: pivots, scan, symmetry, fingerprints (molecular formula), aug-InChI. How to differentiate different conformers of a species?
24. Use [Read The Docs](https://readthedocs.org/) for documentation
26. Find the lowest barrier of a molecule (helpful for judging stability and most likely degradation pathway). See Maeda's work (Adeel's mentor, Japan) GRRM
27. Organize scheduler and job into smaller functions with tests.


### Conformers
1. Look at [MSTor](https://www.sciencedirect.com/science/article/pii/S0010465513001082?via%3Dihub)
3. Use [OMEGA](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2859685/)

### Rotors
1. Implement torsiondrive: https://github.com/lpwgroup/torsiondrive, https://pypi.org/project/torsiondrive/
2. How to DETERMINE rotors for a TS w/o 2D geometry?
4. TS's and rotor scans: when does a rotor invalidate a TS? Determine which rotors to scan in a TS. Maybe everything 1st degree in distance from an atom that has a large displacement for the imaginary freq shouldn't be a pivotal atom. Determine which rotors break the TS and invalidate them.
5. Even if a rotor is invalidated, still change the dihedral if the initial conformer isn't the minimum.
6. Visualize 2-D rotors: https://www.oreilly.com/library/view/python-data-science/9781491912126/ch04.html (Figure 4-34. Label contours on top of an image)

### Tests
1. Processor
2. input and submit files

### Reactions
1. Add dummy RMG families in ARC with templates only
2. Reaction atom mapping: 2D (Matt) and 3D (Duminda)
3. Implement QST2 in G, DEGSM, NEB, KinBot
4. Barrierless CVTST
5. QChem FSM: http://www.q-chem.com/qchem-website/manual/qchem43_manual/sect-approx_hess.html
6. QChem IRC: http://www.q-chem.com/qchem-website/manual/qchem44_manual/sec-IRC.html
7. Auto-generate all H-abs conformational guesses for a TS using brute force
8. NEB: https://www.scm.com/doc/Tutorials/ADF/Transition_State_with_ASE.html, https://wiki.fysik.dtu.dk/ase/ase/neb.html, https://wiki.fysik.dtu.dk/ase/tutorials/neb/idpp.html#idpp-tutorial
9. TS: check normal displacement modes (code by Colin)
10. IRC check
11. Clone and compile GSM automatically in ARC on selected server.
12. If a species rotor scan finds a better conformer, make new TS guesses from it (keep old ones for comparison)

### ESS
1. MRCI (Automated Selection of Active Orbital Spaces: https://pubs.acs.org/doi/10.1021/acs.jctc.6b00156)
2. check and report spin contamination (in molpro, this is in the output.log file(!) as "Spin contamination <S**2-Sz**2-Sz>     0.00000000")
3. check and report T1 and leading C1 coefficient if MRCI is run
4. Add Orca, [TeraChem](https://mtzweb.stanford.edu/research/quantum-chemistry-gpus), psi4, Torsion-drive
7. Implement Mark Payne's suggestion of first running freq and reading the Hess before optimizing a TS in QChem
8. Certain functionals in QChem don't have parallelization of Hessians, so freq jobs are slow. We might be able to speed it up using `IDERIV` set to ` (instead of 2)

### Servers
2. trsh rmg server
3. job arrays (Colin\Brian)
4. How to use Job Arrays: https://arc-ts.umich.edu/software/torque/job-arrays/
5. Solve Eqw status on server: `qmod -cj jobid` if `Eqw` is detected (first wait 30 sec)

### Database
2. mongodb (https://github.com/PACChem/QTC/blob/master/qtc/dbtools.py)
3. see https://pubs.acs.org/doi/abs/10.1021/acs.jpca.5b05448, https://pubs.acs.org/doi/abs/10.1021/jp511403a
4. GDB: http://gdb.unibe.ch/downloads/, https://datarepository.wolframcloud.com/resources/GDB9-Database
5. BigQuery, https://en.wikipedia.org/wiki/BigQuery
6. pandas can be used for JSON and SQL: https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html
7. HDF5, https://www.hdfgroup.org/solutions/hdf5

### Nice-to-have
1. Output a reaction pathway (E0's) from Arkane

### Add a functional iPy notebook test