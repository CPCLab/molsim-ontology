# Using ROBOT Templates with MOLSIM Ontology

A ROBOT template is a table, saved as a TSV file, from which ROBOT builds ontology terms. Each row is one term, and each column is one kind of statement about it. The ontology file that ROBOT builds from a template is called a component. This page explains the one template MOLSIM has, the units template, so that you can read it or write a new template the same way.

> **Do not add units to this template.** MOLSIM takes its units from the Unit Ontology (UO). A unit that UO lacks is proposed to UO; see [Importing and Defining Unit Terms](ImportingAndDefiningTerms.md).

## What the units template holds

The template `src/ontology/templates/molsim_units_component.tsv` defined 10 units that UO did not have, such as femtosecond and kilocalorie per mole. UO added all 10 in its [pull request 97](https://github.com/bio-ontology-research-group/unit-ontology/pull/97), so on 2026-12-02 all 10 MOLSIM classes were retired. Each one now points at the UO class that replaces it.

The template stays in the repository, because a retired term is never deleted: someone's data may still use its identifier.

## The columns

The first row names each column for people. The second row tells ROBOT what to build from the column. The units template has eight columns:

| Column | Second row, for ROBOT | What ROBOT builds from it |
| --- | --- | --- |
| ID | `ID` | the identifier of the term |
| Label | `A rdfs:label` | the name of the term |
| Alternative Term | `A oboInOwl:hasExactSynonym` | synonyms, separated by a vertical bar |
| Definition | `A IAO:0000115` | the definition |
| Parent Class | `SC %` | the parent: the term is a subclass of the class in this cell |
| Deprecated | `AT owl:deprecated^^xsd:boolean` | `true` marks the term as retired |
| Replaced By | `AI IAO:0100001` | the term that replaces a retired term |
| Comment | `A rdfs:comment` | free text; here, the reason the term was retired |

In the second row, `A` means an annotation with text as its value, `AT` an annotation with a typed value such as `true`, and `AI` an annotation whose value is the web address of another term.

## A row before and after it was retired

This is `MOLSIM:010004 obsolete kilocalorie per mole` (class, deprecated), with the definition shortened:

| | Label | Alternative Term | Definition | Parent Class | Deprecated | Replaced By |
| --- | --- | --- | --- | --- | --- | --- |
| Before | kilocalorie per mole | kcal/mol, kilocalorie/mole | A unit of energy per amount of substance, … (UNVERIFIED) | `UO:0000111 energy unit` | | |
| After | obsolete kilocalorie per mole | | OBSOLETE. A unit of energy per amount of substance, … | | true | `UO:1000416 kilocalorie per mole` |

Retiring a term in a template takes the same five steps as in the edit file:

1. Start the label with "obsolete ".
2. Start the definition with "OBSOLETE. " and remove "(UNVERIFIED)".
3. Empty the parent column, so the term no longer sits in the hierarchy.
4. Write `true` in the Deprecated column.
5. Give the replacing term in the Replaced By column, and the reason in the Comment column.

The synonyms were also removed, so that a search for "kcal/mol" finds the UO class `UO:1000416 kilocalorie per mole` (class) and not the retired one.

## How the component is built

The rule in `src/ontology/molsim.Makefile` tells ROBOT how to turn the template into `src/ontology/components/molsim_units_component.owl`:

```makefile
$(COMPONENTSDIR)/molsim_units_component.owl: $(SRC) templates/molsim_units_component.tsv
	$(ROBOT) template --template templates/molsim_units_component.tsv \
		--prefix "MOLSIM: http://purl.obolibrary.org/obo/MOLSIM_" \
		--ontology-iri $(ONTBASE)/components/molsim_units_component.owl \
		annotate --ontology-iri $(ONTBASE)/$@ --output $@
```

The component is listed in `src/ontology/molsim-odk.yaml`, which is what makes ODK include it in every release:

```yaml
components:
  products:
    - filename: molsim_units_component.owl
```

To rebuild the component after you change the template, run:

```bash
sh run.sh make components/molsim_units_component.owl
```

`sh run.sh make test` rebuilds it as well. Commit the template and the rebuilt component together.

## Writing a new template

- Take identifiers from your own range in `src/ontology/molsim-idranges.owl`, and never use an identifier that a retired term already has.
- End each new definition with "(UNVERIFIED)" until a domain expert has checked it. The checks in `make test` fail on a term that has no verification state.
- Registering a new component in `molsim-odk.yaml` needs `sh run.sh make update_repo`. That command also rewrites other files, including the CI workflow and `.gitignore`. Read `git diff --stat` afterwards, and undo every change you did not intend.

## Further Resources

- [ROBOT Template Documentation](http://robot.obolibrary.org/template)
- [ODK Documentation](https://github.com/INCATools/ontology-development-kit/blob/master/docs/index.md)
