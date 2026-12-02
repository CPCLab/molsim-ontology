# Importing and Defining Unit Terms

MOLSIM takes its units from the Unit Ontology (UO) and does not define units of its own. This page shows how to import a unit from UO, and what to do when UO does not have the unit you need.

## Importing a unit from UO

### 1. Add the unit to the terms list

Open `src/ontology/imports/uo_terms.txt` and add the UO identifier of each unit you need, one per line. Write the label after a `#`, so that people can read the list:

```
UO:0000010 # second
UO:1000417 # kilojoule per mole
```

### 2. Rebuild the UO import

```bash
sh run.sh make refresh-uo
```

This downloads UO and copies each listed unit into `src/ontology/imports/uo_import.owl`, together with the classes above it in UO's hierarchy, such as `UO:1000010 second based unit` (class) for a second. The copy uses ROBOT's MIREOT method, which takes single terms out of another ontology without taking the rest of it.

**Where UO is downloaded from, as of 2026-12-02.** Normally the import is built from UO's latest release. At the moment it is built from a fixed commit of UO's source file, because 44 units that MOLSIM needs were added to UO after its latest release, `v2026-10-12`. The rule that does this is the section "Mirror download for uo" in `src/ontology/molsim.Makefile`. When UO publishes a release that holds these units, that section is deleted and the import is built from the release again.

### 3. Check the result

```bash
sh run.sh make test
```

Then read the changes to `src/ontology/imports/uo_import.owl`. The new units should be there, and no unit should have disappeared.

## When UO does not have the unit

Do not define the unit in MOLSIM. Propose it to UO instead, as an issue or a pull request in [UO's repository](https://github.com/bio-ontology-research-group/unit-ontology). The 44 units UO added for molecular simulation came this way, through [UO pull request 97](https://github.com/bio-ontology-research-group/unit-ontology/pull/97). Once UO has added the unit, import it as described above.

Until UO has the unit, give the value in a unit UO already has, where that is possible. For example, a box volume in cubic ångström can be converted to cubic nanometers.

**Why not define it in MOLSIM?** A unit defined in MOLSIM has to be retired as soon as UO adds the same unit, and data that used the MOLSIM identifier then points at a retired term. This happened to 10 MOLSIM units on 2026-12-02; [Using ROBOT Templates](AddingComponents.md) shows them.
