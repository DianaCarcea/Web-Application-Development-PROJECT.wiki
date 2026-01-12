# ArP – Artwork Provenance

**Tags:** project, infoiasi, wade, web

## Overview
ArP (Artwork Provenance) is a semantic web platform developed as part of the WADe course at the Faculty of Computer Science, Iași. The application manages and explores the provenance of artistic works using Linked Open Data technologies.

It transitions Romanian national heritage data from a siloed existence to an active node in the Semantic Web, integrating local records (CIMEC) with global knowledge bases (Wikidata, Getty Vocabularies).

## Team
- **Team name:** ArtSynergy
- **Members:** Carcea Diana, Carcea Răzvan


## Contributions
### Carcea Diana
- **Role:** Full-Stack Developer & Semantic Data Engineer
- **Key Contributions:**
  1. Designed the **ARP Ontology**, extending W3C PROV-O to model the Entity-Activity-Agent triad.
  2. Implemented the **ETL Pipeline** (`LidoToTtlConverter`) to transform legacy LIDO XML files into valid RDF/Turtle.
  3. Implemented the **SPARQL Endpoint** and the transactional data access layer using Apache Jena.
  4. Developed the **ArP Query Service** (Frontend SPA) and the dynamic JavaScript logic for visualizing SPARQL results in a user-friendly table format.
  5. Authored the **Technical Report** and **User Guide**.

### Carcea Răzvan
- **Role:** Backend Developer & Integration Specialist
- **Key Contributions:**
  1. Designed the **Hybrid Spring Boot Architecture** (MVC + REST API) ensuring scalability.
  2. Developed the **Knowledge Reconciliation** modules (`GettyFetcher`, `WikidataMuseumFetcher`) to link local entities to global vocabularies (Wikidata, AAT, ULAN).
  3. Designed and implemented the **Semantic Recommendation Engine** (calculating related artworks by museum, category, or artist).
  4. Configured the **OpenAPI (Swagger)** documentation integration.
  5. Authored the **Technical Report** and **User Guide**.

## Project Status
- [x] Project proposal defined
- [x] Repository and Wiki created
- [x] System architecture designed (Spring Boot Hybrid MVC)
- [x] RDF knowledge model implemented (PROV-O extension)
- [x] SPARQL endpoint available (with predefined queries)
- [x] Web application implemented and tested
- [x] Deployment ready

## Deliverables

### 1. Public Project Wiki
- **Description:** This Wiki documents the project evolution and serves as the main entry point for all deliverables.
- **Status:** Completed
- **Location:** This Wiki

### 2. System Architecture and Design Documentation
- **Description:** The ArP platform follows a Hybrid Spring MVC Architecture, designed to serve both human users (via HTML/Thymeleaf) and automated clients (via REST/JSON). The system is built upon Spring Boot and uses Apache Jena as an embedded Semantic Knowledge Graph. The architecture is documented using the C4 Model approach to visualize the system at different levels of abstraction.
- **Artifacts:**
<details>
  <summary>Click to view C4 Diagrams</summary>
  - C4 Model diagrams (Context, Container, Component, Class)
</details>
- **Status:** Planned
- **Location:** To be added

### 3. API Specification
- **Description:** Formal specification of the application API, exposed via REST (OpenAPI) or GraphQL.
- **Status:** Planned
- **Location:** To be added

### 4. Technical Report (Scholarly HTML)
- **Description:** Comprehensive technical report describing data models, APIs, RDF knowledge modeling, SPARQL queries, and Linked Data compliance.
- **Status:** Planned
- **Location:** To be added

### 5. Deployed Web Application
- **Description:** Fully implemented and deployed version of the ArP platform.
- **Status:** Planned
- **Location:** To be added

## External Data Sources
- Wikidata
- DBpedia
- Europeana

## Further Development
This Wiki will be continuously updated to reflect the current status of the project and to reference newly delivered artifacts.
