# Mondo Disease Ontology at a glance

![Mondo Disease Ontology overview: Top level; Reused ontologies; Diseases](overview.svg)

Drawn from Mondo v2026-12-01. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (14), Occurrents (3) |
| Reused ontologies | Uberon anatomy (5,356), Human Phenotype Ontology (4,799), Gene Ontology (3,604), NCBI Taxonomy (2,279), ChEBI chemicals (1,267), Cell Ontology (1,219) |
| Diseases | Cancer and tumors (4,050), Infectious disease (1,079), Cardiovascular (1,510), Nervous system (3,689), Metabolic (2,079), Immune system (1,571), Other human disease (8,981), Animal disease (8,319) |

## Relationships on the map

- Cancer and tumors → `disease has location` → Uberon anatomy
- Infectious disease → `disease has infectious agent` → NCBI Taxonomy
- Other human disease → `disease has location` → Uberon anatomy
- Other human disease → `disease has feature` → Human Phenotype Ontology
- Cardiovascular → `disease has location` → Uberon anatomy
- Animal disease → `disease has infectious agent` → NCBI Taxonomy
- Metabolic → `disease caused by disruption of` → Gene Ontology
- Cell Ontology → `capable of` → Gene Ontology
- Infectious disease → `disease has feature` → Human Phenotype Ontology

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
