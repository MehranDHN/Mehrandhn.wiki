# 🌟 Virtual Reunification of Persian Heritage

**Making Cultural Resources Accessible, Interoperable, and Alive through Open Standards**

*A MehranDHN Digital Humanities Portfolio*

![Hero Image - Persian Heritage Network](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/hero.jpg)  

This Wiki page presents the complete **slide deck** of the *Illuminating Persian Heritage* presentation as a living, expandable documentation hub for the entire MehranDHN Digital Cultural Heritage ecosystem. Each section mirrors one slide/frame, enriched with additional context, technical details, links to the actual GitHub repositories, and practical next steps.

---

## 1. Reconstructing Dispersed Heritage

![Slide 2 - Reconstructing Dispersed Heritage](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s2.jpg)

**The Problem**  
Persian GLAM (Galleries, Libraries, Archives, Museums) resources are globally scattered across disparate collections — often locked behind institutional walls, fragmented formats, and limited accessibility.

**The Mission**  
Transform isolated physical artifacts into connected digital assets using **IIIF**, **RDF/OWL**, and community-driven pipelines.

**Context & Roadmap**  
This foundational slide sets the stage for *virtual reunification*. Our 10 repositories directly address this by creating machine-readable bridges between Yale’s Ghassem Ghani collection, OPenn manuscripts, Herzfeld archives, Golestan Palace albums, and the dispersed Houghton Shahnameh folios.  
**Next milestone**: Full cross-collection SPARQL queries that treat physically separated items as a single unified graph.

---

## 2. Beyond Storage: The Shift from FAIR to LOUD

![Slide 3 - FAIR to LOUD Bridge Map](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s3.jpg)

**The Bridge Map**  
- **FAIR** (Findable, Accessible, Interoperable, Reusable) provides the foundation.  
- **IIIF**, **RDF/OWL**, and **Pipelines** activate the data into **LOUD** (Linked Open Usable Data).

**Context & Roadmap**  
While FAIR ensures discoverability, LOUD makes the data *actively usable* by humans and machines alike. Every repository in this portfolio implements this shift: IIIF for visual delivery + RDF/OWL for semantic depth.  
**Current status**: All projects now publish both IIIF manifests *and* `.ttl` graphs.  
**Roadmap**: Publish a public SPARQL endpoint for the entire Persian Heritage Super Collection by Q3 2026.

---

## 3. The Core Pillars of the Ecosystem

![Slide 4 - Core Pillars](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s4.jpg)

- **Semantic Depth (Machine)**: Rich RDF knowledge graphs aligned with CIDOC-CRM, schema.org, and SPARQL-ready datasets.  
- **Visual Excellence (Human)**: High-resolution, zoomable, annotatable access via IIIF Presentation API 3.  
- **Cultural Reunification (Mission)**: Ethical, open-access virtual reconstruction of dispersed collections (Qajar documents, Shah Tahmasp folios, etc.).

**Context & Roadmap**  
These three pillars are implemented across *all* repositories. The Shahnama-Of-Shah-Tahmsap and AlbumKhaneh projects exemplify the visual + semantic marriage; ghani-persian-kg and HerzfeldDocuments demonstrate deep archival modeling.

---

## 4. Anchoring Heritage in Global Data Standards

![Slide 5 - Global Data Standards](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s5.jpg)

- Getty AAT / TGN → art concepts & place names  
- LCSH → subject headings  
- Wikidata → entity reconciliation  
- CIDOC-CRM / mdhn → provenance & events  
- FHKB → genealogical relationships

**Context & Roadmap**  
The custom `mdhn:` ontology (used in nearly every repo) acts as the glue between these international standards and Persian-specific needs. All entities are reconciled against Wikidata where possible, enabling seamless linking to global Linked Open Data clouds.

---

## 5. Visual Excellence: The Mirador 3 Interface

![Slide 6 - Mirador 3 Demo](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s6.jpg)

**Key Features Highlighted**:
- Deep zoom via IIIF API 3  
- Multi-window workspace for side-by-side comparison of dispersed folios  
- Dynamic metadata sidebar fed by controlled vocabularies  
- Annotations powered by JSON-LD

**Context & Roadmap**  
Live demo: [Persian Cultural Heritage Super Collection in Mirador](https://iiif.biblissima.fr/mirador3/?iiif-content=https://raw.githubusercontent.com/MehranDHN/IIIFCollection/refs/heads/master/IIIFCollection/IIIF2Collection.json)  
**Roadmap**: Add annotation server support and Persian UI localization in 2026.

---

## 6. The Repository Landscape at a Glance

![Slide 7 - Repository Table](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s7.jpg)

| Project Repository              | Cultural Domain     | Source Format       | Ontological Framework      | Primary Output          |
|--------------------------------|---------------------|---------------------|----------------------------|-------------------------|
| Shahnama-Of-Shah-Tahmsap      | Art/Folios         | Scattered Images   | CIDOC-CRM / FHKB          | IIIF Manifests         |
| ghani-persian-kg              | Archival Papers    | Scraping Pipeline  | Custom / RDF              | SPARQL Endpoints       |
| HerzfeldDocuments             | Archival Sketches  | EAD XML            | Custom Ontology           | RDF Graph              |
| AlbumKhaneh                   | Photographs        | Internet Archive   | Photo Ontology            | IIIF + Wikidata        |
| KG4OPennResources             | Manuscripts        | TEI/XML            | TEI Ontology              | RDF/SPARQL             |

**Context & Roadmap**  
This table covers the core active tracks. Remaining repositories (IIIFCollection, MLDCH, Orchestrating-DCHD, ArchResources, Khaleghi_Motlagh_Shahname) serve as infrastructure and textual layers.

---

## 7. Track 1: Reassembling Visual Heritage

![Slide 8 - Track 1 Visual](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s8.jpg)

- **Shahnama-Of-Shah-Tahmsap**: Modeling the dispersed Houghton Shahnameh (268 paintings) with OWL 2 and FHKB genealogy.  
- **AlbumKhaneh**: Semantic linking of Golestan Palace and traveler photo albums via Internet Archive IIIF + Wikidata.

**Context & Roadmap**  
Virtual reunification in action — folios and photos that were physically separated for centuries are now viewable side-by-side with full semantic context.

---

## 8. Track 2: Modeling Archival Documents

![Slide 9 - Track 2 Archival](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s9.jpg)

- **ghani-persian-kg**: Full KG mirror of the Ghassem Ghani Qajar collection at Yale.  
- **HerzfeldDocuments**: Ernst Herzfeld archaeological papers and Persepolis sketches.  
- **KG4OPennResources**: Direct TEI/XML → RDF pipelines for OPenn Persian/Islamic manuscripts.

**Context & Roadmap**  
Includes example TEI/XML snippets and the resulting RDF graph model (Document → Person → Place → Date relationships).

---

## 9. Track 3: Infrastructure and Orchestration

![Slide 10 - Track 3 Orchestration](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s10.jpg)

- **MLDCH** (Multi-Layered Aggregator): Community framework for IIIF super-collections and volunteer governance.  
- **Orchestrating-DCHD**: Production pipelines using Internet Archive APIs and IIIF 3.0 with Colab notebooks.

**Context & Roadmap**  
This layer turns individual repos into a scalable, community-owned ecosystem.

---

## 10. The Shared to Shared Data Refinement Pipeline

![Slide 11 - Data Pipeline](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s11.jpg)

**Four-Step Process**:
1. Scraping & Harvesting (TEI/XML, EAD, images)  
2. Semantic Enrichment (mdhn: ontologies + reconciliation)  
3. RDF/OWL Conversion (CIDOC-CRM & schema.org)  
4. SPARQL Availability (.ttl files)

**Context & Roadmap**  
This reusable pipeline is documented with Colab notebooks in Orchestrating-DCHD and is being packaged as a GitHub Action for easier community adoption.

---

## 11. The Virtual Reunification Equation

![Slide 12 - Reunification Equation](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s12.jpg)

**Pixels (IIIF) + Context (RDF/SPARQL) = Alive**

**Context & Roadmap**  
Institutional servers provide high-resolution images; MehranDHN repositories provide the semantic layer. The result is a living digital ecosystem rather than static files.

---

## 12. A Unified Digital Ecosystem

![Slide 13 - Unified Ecosystem](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s13.jpg)

The main demo integrates art, architecture, historical photographs, and manuscripts into a single dynamic, hierarchical IIIF catalog.  
**Cross-repository querying** example: Trace a Qajar personality across Yale documents (Ghani KG) and Golestan Palace photographs (AlbumKhaneh) in one SPARQL query.

---

## 13. Bridging Institutions and Open Communities

![Slide 14 - Bridging Communities](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s14.jpg)

- **Researchers**: Complex semantic queries on iconography, chronologies, genealogy.  
- **Educators & Artists**: Embed Mirador/Universal Viewer directly.  
- **The Community**: Volunteer-driven virtual repatriation with Persian-language support.

---

## 14. Clone, Query, Explore

![Slide 15 - Getting Started](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s14.jpg)

```bash
# Example: Explore Ghani KG
git clone https://github.com/MehranDHN/ghani-persian-kg.git
# Load data/rdf/ghani-full.ttl into GraphDB / Oxigraph / Stardog

---

Built with ❤️ for Persian cultural heritage in the digital era.