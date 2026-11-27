# Aviation Knowledge Graph

A knowledge graph of the global aviation network that connects **airlines, airports, routes, aircraft models, countries and continents**. The graph is queried with **SPARQL** and the results are visualised in **Python**.

*Group project (4 students) for the course Knowledge & Data, Vrije Universiteit Amsterdam, 2025.*

## Goal
Air travel data is spread over many separate datasets. By linking them semantically, the graph makes it possible to explore questions such as which aircraft fly which routes, or how airports are distributed over countries and continents. The intended users are stakeholders in the aviation sector, such as airlines, investors and policymakers.

## Competency questions
| | Question |
|---|---|
| **CQ1** | Which airlines fly to the most distinct destinations? |
| **CQ2** | Which airports appear as a destination in the most routes? |
| **CQ3** | Which cities have more than three airports? |

## How it was built
1. **Ontology design:** an OWL ontology in **Protégé** with classes such as `Airline`, `Airport`, `Route`, `AircraftModel`, `Country` and `Continent`, linked by object properties such as `usesAirline`, `hasDestinationAirport` and `isInCity`.
2. **Data integration:** five CSV datasets from [OpenFlights](https://openflights.org/data.html) (aircraft, airlines, airports, countries and routes) were cleaned and converted to RDF (Turtle) with custom mappings. Aircraft engine data was added from **DBpedia** with a SPARQL query.
3. **Querying and visualisation:** the graph is loaded into **GraphDB**. A Jupyter notebook runs the competency questions as SPARQL queries via `SPARQLWrapper` and visualises the top 10 results with **pandas** and **matplotlib**.

## Repository contents
| File | Description |
|---|---|
| `ontology_aviation.ttl` | The ontology: classes and properties |
| `instances_aviation.ttl` | The instance data converted from OpenFlights (≈ 22 MB) |
| `aviation_queries.ipynb` | SPARQL queries for CQ1–CQ3 and the visualisation |

## How to run
1. Install [GraphDB](https://graphdb.ontotext.com/) and create a repository named `projectaviation`.
2. Import `ontology_aviation.ttl` and `instances_aviation.ttl` into that repository.
3. Install the Python packages: `pip install SPARQLWrapper pandas matplotlib numpy`
4. Run `aviation_queries.ipynb`. It connects to `http://localhost:7200/repositories/projectaviation`.

## Tools
Protégé · OWL / RDF (Turtle) · GraphDB · SPARQL · DBpedia · Python (SPARQLWrapper, pandas, matplotlib, NumPy) · Jupyter Notebook

## Data source
Flight data from [OpenFlights](https://openflights.org/data.html), available under the Open Database License (ODbL). The route data is outdated and is used for illustration only.

## Team
This project was developed as a group assignment by a team of four students.

**My contribution:** Together with the team, I developed the concept and the top-down design of the ontology (classes, properties and restrictions). I tested the ontology by writing and running SPARQL queries to verify that the competency questions could be answered, and co-wrote the final report.
