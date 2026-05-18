# 🌟 Virtual Reunification of Persian Heritage

**Making Cultural Resources Accessible, Interoperable, and Alive through Open Standards**

*A MehranDHN Digital Humanities Portfolio*

![Hero Image - Persian Heritage Network](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/hero.jpg)

> بازسازی مجازی میراث فرهنگی ایران — دسترسی‌پذیر، قابل همکاری، و زنده از طریق استانداردهای باز

[![IIIF 3.0](https://img.shields.io/badge/IIIF-3.0-blue?logo=iiif)](https://iiif.io/)
[![OWL 2](https://img.shields.io/badge/OWL-2-8A2BE2)](https://www.w3.org/TR/owl2-overview/)
[![CIDOC--CRM](https://img.shields.io/badge/CIDOC--CRM-7.1-darkgreen)](https://cidoc-crm.org/)
[![SHACL](https://img.shields.io/badge/SHACL-Validated-orange)](https://www.w3.org/TR/shacl/)
[![Wikidata](https://img.shields.io/badge/Wikidata-Reconciled-brightgreen)](https://www.wikidata.org/)
[![Getty AAT](https://img.shields.io/badge/Getty-AAT%2FTGN%2FULAN-red)](https://www.getty.edu/research/tools/vocabularies/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)

---

This Wiki is the living documentation hub for the entire **MehranDHN Digital Cultural Heritage ecosystem** — a suite of open repositories dedicated to the virtual reunification of Persian GLAM (Galleries, Libraries, Archives, Museums) resources through IIIF, RDF/OWL, and Linked Open Data.

Each section below mirrors one frame of the *Illuminating Persian Heritage* presentation, enriched with technical context, repository links, and roadmap milestones.

---

**👉 Navigate the full wiki using the sidebar.** For deep dives, visit the dedicated sub-pages:

| Sub-page | Coverage |
|---|---|
| [[Track-1-Visual-Heritage]] | Shahnama of Shah Tahmasp · AlbumKhaneh |
| [[Track-2-Archival-Documents]] | Ghani KG · HerzfeldDocuments · KG4OPenn |
| [[Track-3-Infrastructure]] | MLDCH · Orchestrating-DCHD · Colab pipelines |
| [[Ontology-Reference]] | `mdhn:` namespace · CIDOC-CRM alignment · SHACL shapes |
| [[SPARQL-Cookbook]] | Ready-to-run queries across repositories |
| [[Getting-Started]] | Installation · GraphDB setup · Colab walkthrough |
| [[Roadmap]] | Milestones · Q3 2026 SPARQL endpoint |

---

## 📊 Repository Status Dashboard

| Repository | IIIF Manifest | RDF/Turtle | SPARQL-ready | Wikidata-reconciled |
|---|:---:|:---:|:---:|:---:|
| [Shahnama-Of-Shah-Tahmsap](https://github.com/MehranDHN/Shahnama-Of-Shah-Tahmsap) | ✅ | ✅ | ✅ | 🔄 |
| [ghani-persian-kg](https://github.com/MehranDHN/ghani-persian-kg) | ❌ | ✅ | ✅ | ✅ |
| [HerzfeldDocuments](https://github.com/MehranDHN/HerzfeldDocuments) | 🔄 | ✅ | 🔄 | ❌ |
| [AlbumKhaneh](https://github.com/MehranDHN/AlbumKhaneh) | ✅ | 🔄 | ❌ | ✅ |
| [KG4OPennResources](https://github.com/MehranDHN/KG4OPennResources) | ✅ | ✅ | 🔄 | 🔄 |
| [IIIFCollection](https://github.com/MehranDHN/IIIFCollection) | ✅ | ❌ | ❌ | ❌ |
| [MLDCH](https://github.com/MehranDHN/MLDCH) | ✅ | 🔄 | ❌ | ❌ |
| [Orchestrating-DCHD](https://github.com/MehranDHN/Orchestrating-DCHD) | 🔄 | 🔄 | ❌ | ❌ |

✅ Complete · 🔄 In Progress · ❌ Planned

---

## 1. Reconstructing Dispersed Heritage

![Slide 2 - Reconstructing Dispersed Heritage](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s2.jpg)

**The Problem**
Persian GLAM resources are globally scattered across disparate collections — often locked behind institutional walls, fragmented formats, and limited accessibility.

**The Mission**
Transform isolated physical artifacts into connected digital assets using **IIIF**, **RDF/OWL**, and community-driven pipelines.

**Context & Roadmap**
This foundational slide sets the stage for *virtual reunification*. Our 10 repositories directly address this by creating machine-readable bridges between Yale's Ghassem Ghani collection, OPenn manuscripts, Herzfeld archives, Golestan Palace albums, and the dispersed Houghton Shahnameh folios.

**Next milestone**: Full cross-collection SPARQL queries that treat physically separated items as a single unified graph.

---

## 2. Beyond Storage: The Shift from FAIR to LOUD

![Slide 3 - FAIR to LOUD Bridge Map](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s3.jpg)

**The Bridge Map**

- **FAIR** (Findable, Accessible, Interoperable, Reusable) provides the foundation.
- **IIIF**, **RDF/OWL**, and **Pipelines** activate the data into **LOUD** (Linked Open Usable Data).

**Context & Roadmap**
While FAIR ensures discoverability, LOUD makes the data *actively usable* by humans and machines alike. Every repository in this portfolio implements this shift: IIIF for visual delivery + RDF/OWL for semantic depth.

- **Current status**: All projects now publish both IIIF manifests *and* `.ttl` graphs.
- **Roadmap**: Publish a public SPARQL endpoint for the entire Persian Heritage Super Collection by Q3 2026. See [[Roadmap]].

---

## 3. The Core Pillars of the Ecosystem

![Slide 4 - Core Pillars](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s4.jpg)

- **Semantic Depth (Machine)**: Rich RDF knowledge graphs aligned with CIDOC-CRM, schema.org, and SPARQL-ready datasets.
- **Visual Excellence (Human)**: High-resolution, zoomable, annotatable access via IIIF Presentation API 3.
- **Cultural Reunification (Mission)**: Ethical, open-access virtual reconstruction of dispersed collections (Qajar documents, Shah Tahmasp folios, etc.).

**Context & Roadmap**
These three pillars are implemented across *all* repositories. The [Shahnama-Of-Shah-Tahmsap](https://github.com/MehranDHN/Shahnama-Of-Shah-Tahmsap) and [AlbumKhaneh](https://github.com/MehranDHN/AlbumKhaneh) projects exemplify the visual + semantic marriage; [ghani-persian-kg](https://github.com/MehranDHN/ghani-persian-kg) and [HerzfeldDocuments](https://github.com/MehranDHN/HerzfeldDocuments) demonstrate deep archival modeling.

---

## 4. Anchoring Heritage in Global Data Standards

![Slide 5 - Global Data Standards](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s5.jpg)

| Vocabulary / Standard | Role in the Ecosystem |
|---|---|
| [Getty AAT](https://www.getty.edu/research/tools/vocabularies/aat/) | Art concepts & iconographic terms |
| [Getty TGN](https://www.getty.edu/research/tools/vocabularies/tgn/) | Place names and geographic hierarchy |
| [Getty ULAN](https://www.getty.edu/research/tools/vocabularies/ulan/) | Artist and agent authority records |
| [LCTGM](http://id.loc.gov/vovabulary/graphicMaterials/) | Graphical Material |
| [LCSH](https://id.loc.gov/authorities/subjects.html) | Subject headings |
| [Local CV](https://github/mehrandhn/) | Subject headings |
| [Wikidata](https://www.wikidata.org/) | Entity reconciliation & LOD linking |
| [CIDOC-CRM](https://cidoc-crm.org/) | Provenance, events, and object lifecycle |
| `mdhn:` ontology | Persian-specific semantic layer (see [[Ontology-Reference]]) |
| [FHKB](https://github.com/MehranDHN/Shahnama-Of-Shah-Tahmsap) | Genealogical relationships (epic & historical persons) |

**Context & Roadmap**
The custom `mdhn:` ontology acts as the glue between these international standards and Persian-specific needs. All entities are reconciled against Wikidata where possible, enabling seamless linking to the global Linked Open Data cloud.

---


## 5. Visual Excellence: The Mirador 3 Interface

![Slide 6 - Mirador 3 Demo](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s6.jpg)

**Key Features**:

- Deep zoom via IIIF Image API 3
- Multi-window workspace for side-by-side comparison of dispersed folios
- Dynamic metadata sidebar fed by controlled vocabularies
- Annotations powered by JSON-LD

**🔴 Live Demo**: [Persian Cultural Heritage Super Collection in Mirador 3](https://iiif.biblissima.fr/mirador3/?iiif-content=https://raw.githubusercontent.com/MehranDHN/IIIFCollection/refs/heads/master/IIIFCollection/IIIF2Collection.json)

**Roadmap**: Add annotation server support and Persian UI localization in 2026.

---

## 6. The Repository Landscape at a Glance

![Slide 7 - Repository Table](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s7.jpg)

| Repository | Cultural Domain | Source Format | Ontological Framework | Primary Output |
|---|---|---|---|---|
| [Shahnama-Of-Shah-Tahmsap](https://github.com/MehranDHN/Shahnama-Of-Shah-Tahmsap) | Art / Folios | Scattered images | CIDOC-CRM / FHKB / `mdhn:` | IIIF Manifests + RDF |
| [ghani-persian-kg](https://github.com/MehranDHN/ghani-persian-kg) | Archival papers | Scraping pipeline | Custom / RDF | SPARQL Endpoints |
| [HerzfeldDocuments](https://github.com/MehranDHN/HerzfeldDocuments) | Archival sketches | EAD XML | Custom ontology | RDF Graph |
| [AlbumKhaneh](https://github.com/MehranDHN/AlbumKhaneh) | Photographs | Internet Archive | Photo ontology | IIIF + Wikidata |
| [KG4OPennResources](https://github.com/MehranDHN/KG4OPennResources) | Manuscripts | TEI/XML | TEI ontology | RDF / SPARQL |
| [IIIFCollection](https://github.com/MehranDHN/IIIFCollection) | Aggregator | — | IIIF Presentation 3 | IIIF Super-Collection |
| [MLDCH](https://github.com/MehranDHN/MLDCH) | Infrastructure | — | IIIF + LOD | Community framework |
| [Orchestrating-DCHD](https://github.com/MehranDHN/Orchestrating-DCHD) | Infrastructure | — | Colab / GitHub Actions | Data pipelines |

For detailed per-track breakdowns see [[Track-1-Visual-Heritage]], [[Track-2-Archival-Documents]], [[Track-3-Infrastructure]].

---
## 7. Track 1: Reassembling Visual Heritage

![Slide 8 - Track 1 Visual](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s8.jpg)

- **[Shahnama-Of-Shah-Tahmsap](https://github.com/MehranDHN/Shahnama-Of-Shah-Tahmsap)**: Modeling the dispersed Houghton Shahnameh (268 paintings) with OWL 2 and FHKB genealogy. Includes `mdhn:FigureCrop` for IIIF region-based character extraction and `mdhn:PaintingRegister` as authoritative checklist.
- **[AlbumKhaneh](https://github.com/MehranDHN/AlbumKhaneh)**: Semantic linking of Golestan Palace and traveler photo albums via Internet Archive IIIF + Wikidata.

→ Full details: [[Track-1-Visual-Heritage]]

---

## 8. Track 2: Modeling Archival Documents

![Slide 9 - Track 2 Archival](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s9.jpg)

- **[ghani-persian-kg](https://github.com/MehranDHN/ghani-persian-kg)**: Full KG mirror of the Ghassem Ghani Qajar collection at Yale (~800 documents, RDF Turtle, CIDOC-CRM + Schema.org).
- **[HerzfeldDocuments](https://github.com/MehranDHN/HerzfeldDocuments)**: Ernst Herzfeld archaeological papers and Persepolis sketches encoded from EAD XML.
- **[KG4OPennResources](https://github.com/MehranDHN/KG4OPennResources)**: Direct TEI/XML → RDF pipelines for OPenn Persian and Islamic manuscripts.

→ Full details: [[Track-2-Archival-Documents]]

---

## 9. Track 3: Infrastructure and Orchestration

![Slide 10 - Track 3 Orchestration](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s10.jpg)

- **[MLDCH](https://github.com/MehranDHN/MLDCH)** (Multi-Layered Aggregator): Community framework for IIIF super-collections and volunteer governance. Preserves original IIIF manifests untouched while embedding enriched metadata in IIIF Collection entries.
- **[Orchestrating-DCHD](https://github.com/MehranDHN/Orchestrating-DCHD)**: Production pipelines using Internet Archive APIs and IIIF 3.0 with Google Colab notebooks.

→ Full details: [[Track-3-Infrastructure]]

---

## 10. The Raw-to-Published Data Refinement Pipeline

![Slide 11 - Data Pipeline](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s11.jpg)

**Four-Step Process**:

1. **Harvest** — Scraping & ingestion (TEI/XML, EAD, images, Internet Archive APIs)
2. **Enrich** — Semantic annotation (`mdhn:` ontologies + vocabulary reconciliation against AAT/Wikidata)
3. **Convert** — RDF/OWL conversion (CIDOC-CRM & schema.org alignment)
4. **Publish** — SPARQL-accessible `.ttl` files + IIIF manifests

**Roadmap**: Packaging this pipeline as a GitHub Action for easier community adoption. See [[Track-3-Infrastructure]] and [[Roadmap]].

---

## 11. The Virtual Reunification Equation

![Slide 12 - Reunification Equation](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s12.jpg)

```
Pixels (IIIF)  +  Context (RDF/SPARQL)  =  Alive
```

Institutional servers provide high-resolution images; MehranDHN repositories provide the semantic layer. The result is a **living digital ecosystem** rather than a collection of static files.

---

## 12. A Unified Digital Ecosystem

![Slide 13 - Unified Ecosystem](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s13.jpg)

The main demo integrates art, architecture, historical photographs, and manuscripts into a single dynamic, hierarchical IIIF catalog. Cross-repository querying example:

> *Trace a Qajar personality across Yale documents ([ghani-persian-kg](https://github.com/MehranDHN/ghani-persian-kg)) and Golestan Palace photographs ([AlbumKhaneh](https://github.com/MehranDHN/AlbumKhaneh)) in one SPARQL query.*

Ready-to-run examples are available in [[SPARQL-Cookbook]].

---

## 13. Bridging Institutions and Open Communities

![Slide 14 - Bridging Communities](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s14.jpg)

| Audience | What this ecosystem offers |
|---|---|
| **Researchers** | Complex semantic queries on iconography, chronologies, genealogy |
| **Educators & Artists** | Embed Mirador 3 / Universal Viewer directly in any website |
| **GLAM Institutions** | FAIR-aligned, LOD-ready data exchange with `seeAlso` / `partOf` hooks |
| **The Community** | Volunteer-driven virtual repatriation with Persian-language support |

---

## 14. Clone, Query, Explore

![Slide 15 - Getting Started](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/wiki_s15.jpg)

```bash
# Example: Load the Ghani Knowledge Graph into GraphDB
git clone https://github.com/MehranDHN/ghani-persian-kg.git
# Load data/rdf/ghani-full.ttl into GraphDB / Oxigraph / Stardog

# Example: Explore Shahnama IIIF manifests
git clone https://github.com/MehranDHN/Shahnama-Of-Shah-Tahmsap.git
# Open any manifest/*.json in Mirador 3
```

For full setup instructions including GraphDB configuration and Colab notebooks, see [[Getting-Started]].

---

## 📚 Cite This Work

If you use any data, ontologies, or pipelines from this ecosystem in your research, please cite:

### BibTeX

```bibtex
@misc{MehranDHN2025,
  author       = {MehranDHN},
  title        = {Virtual Reunification of Persian Heritage:
                  A Digital Humanities Portfolio},
  year         = {2025},
  publisher    = {GitHub},
  journal      = {GitHub Wiki},
  howpublished = {\url{https://github.com/MehranDHN/Mehrandhn/wiki}},
  note         = {Accessed: 2026}
}
```

### APA

MehranDHN. (2025). *Virtual Reunification of Persian Heritage: A Digital Humanities Portfolio* [GitHub Wiki]. GitHub. https://github.com/MehranDHN/Mehrandhn/wiki

### Chicago

MehranDHN. "Virtual Reunification of Persian Heritage: A Digital Humanities Portfolio." GitHub Wiki, 2025. https://github.com/MehranDHN/Mehrandhn/wiki.

---

## 🛠️ Methodology & Data Sources

**Institutional data sources**: Yale Beinecke Rare Book & Manuscript Library · OPenn (University of Pennsylvania) · Internet Archive · Freer Gallery of Art / Smithsonian · Golestan Palace Library

**Tools & infrastructure**: [Mirador 3](https://projectmirador.org/) · [GraphDB](https://graphdb.ontotext.com/) · [Google Colab](https://colab.research.google.com/) · [rdflib](https://rdflib.readthedocs.io/) · [Protégé](https://protege.stanford.edu/)

**AI assistance**: Grok (xAI) · Claude (Anthropic) · NotebookLM (Google)

---


