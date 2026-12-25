<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/molsim-logo-dark.svg">
    <img src="./assets/molsim-logo.svg" alt="MOLSIM Ontology Logo" width="175">
  </picture>
</p>

<h1 align="center">Molecular Simulation Ontology (MOLSIM)</h1>

<p align="center">
  <a href="https://github.com/CPCLab/molsim-ontology/actions/workflows/qc.yml"><img src="https://github.com/CPCLab/molsim-ontology/actions/workflows/qc.yml/badge.svg" alt="QC Status"></a>
  <a href="https://github.com/CPCLab/molsim-ontology/actions/workflows/docs.yml"><img src="https://github.com/CPCLab/molsim-ontology/actions/workflows/docs.yml/badge.svg" alt="Docs Build Status"></a>
  <a href="https://github.com/INCATools/ontology-development-kit"><img src="https://img.shields.io/badge/Powered_by-ODK-blue.svg" alt="Powered by ODK"></a>
  <a href="http://robot.obolibrary.org/"><img src="https://img.shields.io/badge/Powered_by-ROBOT-blue.svg" alt="Powered by ROBOT"></a>
  <a href="https://creativecommons.org/licenses/by/4.0/"><img src="https://img.shields.io/badge/License-CC_BY_4.0-blue.svg" alt="License: CC BY 4.0"></a>
</p>

**MOLSIM** gives shared names and definitions to everything in a biomolecular simulation study: its methods, parameters, software, file formats and results. With them, people and machines can find and reuse a simulation from any engine, such as GROMACS, AMBER or NAMD, which makes simulation data **FAIR**: Findable, Accessible, Interoperable and Reusable.

> ⚠️ **Alpha.** Terms, definitions and the hierarchy can still change. Not yet recommended for production use.

## At a glance

| | |
| --- | --- |
| **Prefix** | `MOLSIM`, namespace `http://purl.obolibrary.org/obo/MOLSIM_` |
| **Live terms** | 2,288 on 2026-12-24: 2,077 classes, 116 data properties, 25 object properties, 69 named individuals, 1 annotation property |
| **Source file** | [`src/ontology/molsim-edit.owl`](src/ontology/molsim-edit.owl), built with ODK and ROBOT |
| **Browse** | [BioPortal](https://bioportal.bioontology.org/ontologies/MOLSIM) · [all terms on one page](https://cpclab.github.io/molsim-ontology/pylode.html) |

```mermaid
%%{init: {"xyChart": {"width": 700, "height": 170, "chartOrientation": "horizontal"}, "themeVariables": {"xyChart": {"plotColorPalette": "#3b6ea5"}}}}%%
xychart-beta
    accTitle: Review state of the live terms
    accDescr: Of the 2,288 live terms on 2026-12-25, 1,207 had been checked by a reviewer and 1,081 had not been checked yet.
    title "Live terms by review state, 2026-12-25"
    x-axis ["Checked by a reviewer: 1,207", "Not checked yet: 1,081"]
    y-axis "Live terms" 0 --> 1300
    bar [1207, 1081]
```

**Expert review is the main work now.** Definitions that end with `(UNVERIFIED)` were drafted with AI assistance and have not been checked yet, so please read them as drafts. A checked term names its reviewer by ORCID.

## What MOLSIM covers

```mermaid
flowchart LR
    accTitle: What MOLSIM covers
    accDescr: MOLSIM follows a simulation from set-up through the run to the analysis. Data formats and the origin of the input data belong to every stage.
    setup["Set up<br/>force fields, water models<br/>molecules, box, restraints"]
    run["Run<br/>engine and version, integrator<br/>thermostat, barostat, hardware"]
    analyse["Analyse<br/>RMSD, free energies<br/>Markov state models"]
    setup --> run --> analyse
    origin["Where inputs came from<br/>PDB, UniProt, publications"] -.-> setup
    data["Data and formats<br/>topology, coordinates<br/>trajectories, units"] -.-> setup & run & analyse
```

MOLSIM is built to answer questions such as: *Which engine, version and hardware produced this trajectory? Which force field, water model and timestep were used? Which enhanced-sampling method, with which collective variables? Which analyses were run, and in which units are the results?*

## How we decide what belongs

```mermaid
flowchart LR
    accTitle: How we decide whether a new term belongs
    accDescr: A new term belongs only if a complete record of a simulation dataset would state it. Terms from a neighbouring field, such as quantum chemistry, go at most 2 levels below the point where that field enters MOLSIM; deeper detail is left to that field's own ontology.
    q(["Would a complete dataset<br/>record state it?"])
    q -- no --> out["Leave it out"]
    q -- yes --> nb(["From a neighbouring field,<br/>such as quantum chemistry?"])
    nb -- no --> add["Add it"]
    nb -- yes --> depth(["At most 2 levels below<br/>where that field enters?"])
    depth -- yes --> add
    depth -- no --> map["Leave it to that field's<br/>ontology; link with a mapping"]
```

A complete record states what was **configured**, what was **computed**, where the inputs **came from**, and what the simulation **ran on**. Details: [Scope and reuse](https://cpclab.github.io/molsim-ontology/custom/ScopeAndReuse/).

## Other ontologies

```mermaid
flowchart TB
    accTitle: Ontologies that MOLSIM reuses or maps to
    accDescr: MOLSIM's software, algorithm and data format branches sit under classes from IAO, which lead up to COB, the agreed top level. MOLSIM reuses classes from STATO, SO and GO, units from UO, and relations from RO and OBI. It links to 15 other vocabularies, such as EDAM, through mappings.
    cob["COB<br/>agreed top level"] --> iao["IAO<br/>software, algorithms<br/>data formats"] --> m(("MOLSIM"))
    m --- stato["STATO<br/>10 statistics"]
    m --- so["SO<br/>29 structure classes"]
    m --- go["GO<br/>1 class"]
    m --- uo["UO<br/>102 unit classes"]
    m --- rel["RO and OBI<br/>relations"]
    m -.-|mappings| maps["15 other vocabularies<br/>such as EDAM"]
```

MOLSIM reuses a term from another OBO ontology when that adds no extra layers above its own terms, and copies only the terms it needs. UO units and some SO classes come with their parents; other terms are copied without them. Everything else is linked by mappings. Details: [Scope and reuse](https://cpclab.github.io/molsim-ontology/custom/ScopeAndReuse/).

## Files and documentation

- **Releases:** pre-releases with a fixed version date are on the [Releases page](https://github.com/CPCLab/molsim-ontology/releases). The latest build is also here: [`molsim.owl`](molsim.owl), [`molsim.obo`](molsim.obo), [`molsim.json`](molsim.json), each with `-base` and `-full` variants. The `.obo` files hold only classes and object properties.
- **Guides:** the [documentation site](https://cpclab.github.io/molsim-ontology/), including [Editing MOLSIM](https://cpclab.github.io/molsim-ontology/custom/EditingMOLSIM/) and [recording values with units](https://cpclab.github.io/molsim-ontology/custom/DataPatterns/).
- **OBO Foundry:** submission is in preparation. After acceptance, the latest release will be at `http://purl.obolibrary.org/obo/molsim.owl`; that address does not work yet.

## Contributing

Questions and ideas go to the [issue tracker](https://github.com/CPCLab/molsim-ontology/issues) or [Discussions](https://github.com/CPCLab/molsim-ontology/discussions). To suggest a term, open a [new issue](https://github.com/CPCLab/molsim-ontology/issues/new/choose) and pick a form. **Domain experts help most by checking definitions**; to join the review, say so in Discussions.

## License and acknowledgements

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Supported by the Helmholtz Metadata Collaboration (HMC) project "ELN-RO" (ZT-I-PF-3-091) and the Helmholtz Foundation Model Initiative project "PROFOUND". Created with the [Ontology Development Kit (ODK)](https://github.com/INCATools/ontology-development-kit).
