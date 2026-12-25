# Scope and reuse of other ontologies

This page explains what MOLSIM covers, how we decide whether a new term belongs, and how MOLSIM reuses and links to other ontologies. The figures were measured on 2026-12-24 in the edit file, `src/ontology/molsim-edit.owl`.

## 1. What MOLSIM covers

**In short:** MOLSIM covers the whole life of a simulation, from setting it up to running it and analysing the results.

- **Computational processes:** molecular dynamics, energy minimization, equilibration and production stages, enhanced-sampling and free-energy workflows, constant-pH molecular dynamics, and QM/MM.
- **Algorithms and methods:** integrators, thermostats and barostats, constraint algorithms such as SHAKE and LINCS, long-range electrostatics such as PME, and enhanced-sampling methods such as metadynamics.
- **Force fields and parameters:** additive and polarizable force fields, water and solvent models, ligand charge models such as RESP, and hydrogen mass repartitioning.
- **System specifications:** the molecules simulated (protein, nucleic acid, membrane, ligand, ions), box types, periodic boundary conditions, ensembles (NVT, NPT), restraints, and pH.
- **Software and hardware:** simulation engines such as GROMACS, AMBER, NAMD and OpenMM, setup and analysis tools, and computing hardware such as GPUs and HPC clusters.
- **Data and formats:** topology, coordinate and trajectory file formats, structural identifiers, and units.
- **Analysis and results:** trajectories, and the results computed from them, such as RMSD, radius of gyration, potential of mean force and Markov state models.
- **Metadata:** simulation parameters and schedules, counts of what a system contains, and where input data came from.

## 2. How we decide whether a new term belongs

**In short:** a new term belongs only if a complete record of a simulation dataset would state it.

The list in section 1 says what MOLSIM covers. The rules below decide whether a *new* term belongs, so that the scope stays stable as MOLSIM grows.

### The test

For any candidate term, we ask:

> **Would a complete record of a simulation dataset need to state it?**

Such a record states four kinds of information:

- what was **configured**, such as the timestep, thermostat or force field;
- what was **computed**, such as RMSD, potential of mean force or free energies;
- where the inputs **came from**, such as a PDB entry, a UniProt accession or a publication;
- what the simulation **ran on**: engine, version and hardware.

If a complete dataset record would not mention a term, MOLSIM does not need it.

We draw the line by **use**, not by subject. "Anything about molecular simulation" has no clear edge, because in computational chemistry every topic connects to every other. "What a dataset record must state" can be checked by opening a real file. This is also how MOLSIM was built: its terms come from the keywords used in AMBER, cpptraj and GROMACS, and from metadata specifications.

**Every new term needs a named reason.** Before we add a term, we name what needs it: a metadata field it fills, a list of values it belongs to, such as force fields or programs, or a competency question it helps answer (see section 3).

### A depth limit for neighbouring fields

MOLSIM touches other fields, such as quantum chemistry, materials science and structural biology. Where it does, it names the tools and choices from that field that a simulation record mentions, and stops there. In practice, terms go **at most two levels** below the point where the other field first enters MOLSIM.

Quantum chemistry is the clearest example. Most biomolecular simulations treat atoms as balls joined by springs, which is fast. Sometimes one small region, such as the place where a chemical reaction happens, is calculated with quantum chemistry instead, which describes the electrons. Mixing the two in one simulation is called QM/MM.

| Where quantum chemistry enters MOLSIM | 1 level below | What MOLSIM does *not* describe |
| --- | --- | --- |
| quantum chemistry engine | Gaussian, Q-Chem | how each program calculates the electrons |
| basis set | auxiliary basis set | which mathematical functions a basis set is made of, and how many are used per atom |

A basis set is the set of mathematical functions a quantum chemistry program uses to describe where the electrons can be. A simulation record says, for example, "the QM region was computed with Gaussian, using basis set 6-31G\*", and MOLSIM can record that. A record never states the equations Gaussian solves, or how 6-31G\* is built. MOLSIM leaves those details to the ontologies of quantum chemistry, and links to them with mappings where useful.

### Older terms

These rules apply to terms added from 2026-07-29 onward. Older terms stay, and are not extended where they fall outside the rules. No term is ever deleted. A term that is withdrawn is marked with `owl:deprecated`. Where a replacement exists, the withdrawn term points to it with `IAO:0100001 term replaced by` (annotation property).

## 3. Competency questions

**In short:** competency questions are the questions an ontology is built to answer.

MOLSIM is designed to describe simulations in enough detail to answer questions such as:

- Which **simulation engine and version** produced this trajectory, and on what **hardware**?
- What **integration timestep**, **thermostat** and **barostat** were used, and in which **ensemble** (NVT, NPT)?
- Which **force fields** and **water model** describe the system, and was **hydrogen mass repartitioning** used?
- What **molecular system** was simulated (protein, nucleic acid, lipid membrane, ligand, ions), and what does it contain (atom and residue counts)?
- Which **enhanced-sampling** or **free-energy** method was used, and with which **collective variables** and **restraints**?
- Which **analyses** were run (for example RMSD, RMSF, potential of mean force, Markov state models), and in which **units** are the results?

## 4. Terms reused from other ontologies

**In short:** when another OBO ontology already has a term we need, we use that term and place it in our hierarchy, instead of making our own.

MOLSIM's hierarchy is organised by topic, so that simulation experts can browse it. We reuse a term only when it sits at the same level of detail as the MOLSIM terms around it. It must also add no extra layers of more general classes above them.

| Ontology | What MOLSIM reuses | How it is used |
| --- | --- | --- |
| **IAO** | 12 classes, such as `IAO:0000010 software` (class), `IAO:0000064 algorithm` (class) and `IAO:0000098 data format specification` (class), and the annotation properties for definitions and term editors | the top of MOLSIM's information branches; see section 5 |
| **STATO** | 10 statistics classes, such as p-value, standard deviation, correlation coefficient and sample mean | placed under MOLSIM's statistical property branch. 8 MOLSIM duplicates were retired and point to the STATO terms |
| **SO** | 29 classes: protein domains, protein secondary structure (helix types and coil) and modified nucleic-acid bases | MOLSIM's protein domain and secondary structure classes sit under SO classes. 4 MOLSIM helix classes were retired in favour of SO |
| **UO** | 102 unit classes | the units for 144 MOLSIM quantity classes, across 18 kinds of unit. MOLSIM never defines its own units; see section 6 |
| **RO** | 8 relations, such as has part, participates in, has input and has output | used instead of defining our own. 2 MOLSIM relations sit under them; see section 5 |
| **OBI** | 4 relations: has specified input, has specified output and their 2 inverses | available for the planned inputs and outputs of a process, which are often information, such as a parameter set or a trajectory. They are not placed under RO's has input and has output, because RO keeps those for material things whose state the process changes |
| **GO** | 1 class, nucleosome | placed under a MOLSIM parent |
| **OMO** | the standard OBO metadata properties | definitions, synonyms and other term metadata |

## 5. The top level: COB and IAO

**In short:** MOLSIM's information branches, such as software, algorithms and data formats, sit under classes from IAO, the Information Artifact Ontology. Each of these IAO classes leads up to IAO's information content entity, which is one of the top-level classes of COB, the agreed top level. Six MOLSIM branches have no parent from another ontology.

Since 2026-08-12, MOLSIM aligns with [COB](https://obofoundry.org/COB/), the Core Ontology for Biology and Biomedicine. OBO Foundry [Principle 5](https://obofoundry.org/principles/fp-005-delineated-content.html) says that mid- and upper-level terms "should be considered for" COB. COB itself includes a few IAO classes, among them `IAO:0000030 information content entity` (class), `IAO:0000104 plan specification` (class) and `IAO:0000027 data entity` (class), which COB calls "data item". The other IAO classes that MOLSIM uses, such as software and algorithm, are not in COB. But in MOLSIM's copy of IAO, each of them leads up to information content entity.

**59 MOLSIM classes sit directly under 10 IAO classes:**

| IAO class | MOLSIM classes directly under it |
| --- | --- |
| `IAO:0000064 algorithm` (class) | 16, for example constraint algorithm, enhanced sampling algorithm and analysis algorithm |
| `IAO:0000030 information content entity` (class) | 13, for example identifier, data source and molecular system specification |
| `IAO:0000010 software` (class) | 10, for example simulation and modeling software, analysis tool and visualization tool |
| `IAO:0000098 data format specification` (class) | 6, for example molecular data format and volumetric data format |
| `IAO:0000595 software script` (class) | 5, for example utility script and workflow script |
| `IAO:0000311 publication` (class) | 3: review article, book chapter and conference paper |
| `IAO:0000025 programming language` (class) | 2: NAB and R |
| `IAO:0000027 data entity` (class) | 2: computed observable and parameter |
| `IAO:0000310 document` (class) | 1: thesis |
| `IAO:0000104 plan specification` (class) | 1: simulation protocol |

**Eight MOLSIM classes were retired in favour of an IAO class.** Each points to its replacement:

- information content entity and plan specification, on 2026-08-12;
- scientific publication source, replaced by `IAO:0000310 document` (class);
- software, algorithm, script, data format and programming language, on 2026-11-30.

**Six MOLSIM branches stay at the top**, with no parent from another ontology: method, model, molecular dynamics process, molecular simulation system, hardware and molecular structural component. `MOLSIM:000000 molecular dynamics process` (class) is linked to `COB:0000082 planned process` (class) by a mapping, not placed under it.

**Two MOLSIM relations sit under RO relations.** `MOLSIM:002167 has simulation stage` (object property) is a narrower kind of `BFO:0000051 has part` (object property). `MOLSIM:002304 continues from` (object property) is a narrower kind of `BFO:0000062 preceded by` (object property).

**MOLSIM contains no BFO class.** It does contain three relations with BFO identifiers: has part, precedes and preceded by. RO publishes them under those identifiers. COB uses BFO's own identifiers where the two overlap, so a full BFO alignment could be added later without retiring or moving any MOLSIM term.

## 6. Units

**In short:** a quantity such as a cutoff distance carries a unit from UO and a decimal value. So "1.2 nm" is recorded as a number with a unit, not as free text.

For example, `MOLSIM:001187 non-bonded cutoff distance` (class) says that its unit is a length unit from UO, and that its value is a decimal number. Quantities such as times and energies follow the same pattern: 144 MOLSIM classes carry it, across 18 kinds of unit.

These statements describe the class. They do not check data. OWL assumes that missing information may exist elsewhere, so it does not report a record that has no unit, or that has the wrong one. Checking records needs a separate validation language such as [SHACL](https://www.w3.org/TR/shacl/). MOLSIM does not provide SHACL rules yet. How to write a value with its unit in your own data is shown on [Writing data with MOLSIM terms](DataPatterns.md).

## 7. Only the chosen terms are copied in

**In short:** we copy only the terms we need, and leave out the upper-level classes of the source ontology.

Most reused terms are copied on their own, without the more general classes above them. There are two exceptions. UO units and a group of SO classes, such as the modified DNA bases, come with their parents, because those parents say what kind of unit or molecule part they are. Each MOLSIM class that sits under a term from another ontology was placed there on purpose. This keeps unwanted upper-level classes out of MOLSIM, and keeps the hierarchy easy to browse for simulation experts.

## 8. Mappings instead of imports

**In short:** when another vocabulary describes the same thing but models it differently, we record a link to it, called a mapping, and copy nothing in.

The mappings are kept in the [SSSOM](https://mapping-commons.github.io/sssom/) format in [`src/ontology/mappings/`](https://github.com/CPCLab/molsim-ontology/tree/main/src/ontology/mappings). 100 mappings reach 15 other vocabularies, among them EDAM for file formats, KiSAO for algorithms such as steepest descent and Metropolis Monte Carlo, and COB. The release also publishes them as SKOS annotations on the MOLSIM terms, so a tool can follow them without reading a separate file.

A mapping is the right choice in three cases:

- **The other vocabulary is not an OBO ontology**, such as EDAM.
- **The other ontology models the thing differently.** For example, PSI-MI treats scientific databases as classes, while MOLSIM treats each database as a named individual.
- **The term would bring a level of detail MOLSIM does not need**, as with the deeper quantum chemistry terms in section 2.

**Materials-modelling ontologies.** [EMMO](https://emmo-repo.github.io/), OSMO and VISO, developed around the European Materials Modelling Council, also describe simulation, using a different top-level framework. MOLSIM focuses on **biomolecular** simulation and is meant to complement that work. Where concepts correspond, we plan to publish SSSOM mappings rather than share an upper ontology, because the two frameworks cannot be combined directly.
