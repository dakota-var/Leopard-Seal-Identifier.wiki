***He kaupapa rangahau me te hangarau mō te tautohu me te aroturuki i ngā popoiangore*** 

*A research and technology project for identifying and tracking leopard seals*

---

## Kupu arataki - Introduction

**Leopard Seal Identification & Tracking** is an independent research and software project investigating how computer vision and machine learning can be used to identify individual leopard seals (*Hydrurga leptonyx*) from photographs.

The project is being developed in Aotearoa New Zealand by **Dakota Varcoe**, an undergraduate student at Te Herenga Waka (Victoria University of Wellington) with interests in machine learning, computer science, and biological sciences.

The project began as an attempt to bring these areas together around a practical ecological question: **can the distinctive markings of individual leopard seals be used to recognise the same animal across photographs, and can machine learning make this process sufficiently reliable and scalable to support ecological research?**

The initial work is focused on developing the software, database, and data-management infrastructure required to investigate that question. Over time, the project may develop into formal university research and potentially a longer-term collaborative conservation research programme.

---

## Ko wai e whakawhanake ana i tēnei kaupapa? - Who is developing this project?

This project is currently being developed independently by **Dakota Varcoe**, a student at Te Herenga Waka (Victoria University of Wellington).

My academic interests sit at the intersection of **artificial intelligence, computer science, and biology**. This project grew from an interest in applying the technical skills developed through computer science and AI study to questions that have a tangible ecological purpose.

The project is intended to explore how computational tools can be designed around a real biological problem, while taking seriously the questions of data provenance, reproducibility, stewardship, and responsible research that go with the use of such tools.

As the project develops, collaboration with relevant researchers, conservation organisations, iwi, hapū, and other knowledge holders may become appropriate. Any such collaboration would be developed on the basis of appropriate relationships, governance, and consent rather than treating communities or their knowledge simply as sources of data.

---


## He aha te take o tēnei kaupapa? - Why this project?

Leopard seals are Antarctic and sub-Antarctic marine mammals that can occasionally be encountered well beyond their primary range, including around Aotearoa New Zealand.

The species is currently classified as Least Concern, but a conservation classification does not remove the value of understanding where individual animals occur, how often they are encountered, and how their distribution and behaviour may change over time.

One particularly interesting characteristic of leopard seals is the individuality of their markings. Their patterns of spots and other visual characteristics can provide information that may allow individual animals to be distinguished from one another.

This creates a potentially useful opportunity for computer vision.

If photographs taken at different times can be reliably linked to the same individual, a collection of otherwise isolated observations can become a longitudinal record of that animal. This could be used to monitor the distribution and movement of the animal, therefore contributing to the understanding of this under-researched species as a whole.

#### Why is there such a lack of research on leopard seals?
- Leopard seals primarily live among Antarctic pack ice - field research is limited to a small number of individuals, is (often prohibitively) expensive, and can be dangerous.
- Unlike most other seal species that gather in colonies, leopard seals are solitary animals. They live and hunt alone.
- There are currently no leopard seals in captivity, and their life cycle is not well understood. For example, there are no recorded instances of leopard seals being observed mating.

#### How can this project contribute to leopard seal research?
- Despite the lack of formal research on leopard seals, sightings of these animals are recorded in many places in the Southern Hemisphere.
- Seeing a leopard seal in the wild is usually a novel experience – therefore, someone who's seen one will probably have taken a photo of it. Many of these photos are uploaded to wildlife photography websites, such as iNaturalist.
- The uniqueness of leopard seals' spots makes it possible to train a computer vision model to identify individual leopard seals from photographs with reasonably high accuracy. These predictions can then be used to monitor the movement and migrations of an individual over its lifetime, and many photos can paint a longitudinal picture of the animal's life cycle.

---

## He aha te raruraru? - What problem is being investigated?

Identifying individual wildlife from photographs is relatively straightforward when only a small number of images and animals are involved. It becomes substantially more difficult as the collection grows.

A large image corpus may contain:

* several photographs of the same individual;
* individuals that have never previously been identified;
* photographs containing multiple animals;
* images taken from different angles and distances;
* substantial variation in lighting and image quality;
* observations collected by many different people; and
* uncertain or conflicting identifications.

Manually comparing every new photograph against every previously identified animal does not scale particularly well.

Machine learning may provide a way of assisting with this process.

The central research problem is therefore:

> **Can the distinctive visual markings of individual leopard seals be used to reliably re-identify animals across photographs, and can this capability be incorporated into a reproducible system for long-term ecological monitoring?**

The precise research question will be refined as the project develops and as existing literature and experimental results establish where the most useful research gaps lie.

---

## Ngā whāinga - Project aims

**The long-term aim is to develop a reliable, reproducible system for supporting individual leopard-seal identification from photographs.**

The proposed system is intended to:

1. collect observations and associated photographs from appropriate sources;
2. preserve information about where and under what conditions those observations were obtained;
3. identify leopard seals within photographs;
4. compare individuals using their distinctive visual characteristics;
5. distinguish known individuals from previously unseen individuals;
6. provide uncertainty estimates or alternative candidate identifications;
7. allow uncertain results to be referred to human reviewers;
8. maintain a catalogue of known individuals;
9. associate observations with individuals over time; and
10. eventually support ecological analysis of sightings, distribution, and movement.

The system is intended to **assist research and human decision-making rather than replace expert judgement**.

---

## Te hanga i te pūnaha - Building the system

The project is being developed as a complete research system rather than solely as an image-classification model.

#### Te kohikohi me te whakahaere raraunga - Data collection and management

A structured database will maintain relationships between:

* observations;
* photographs;
* individual seals;
* observation dates and locations;
* source information;
* image licences;
* machine-learning predictions; and
* human review decisions.

#### Te whakapapa o ngā raraunga - Data provenance

Every research image should remain traceable to its source and original observation wherever possible.

The project will distinguish between original source material and derived products such as:

* cropped images;
* resized images;
* segmentation masks;
* feature embeddings;
* training datasets; and
* model predictions.

This allows later researchers to understand where a result came from and, where possible, reproduce the process that produced it.

Respect of licensing terms tied to the original source material is a key consideration. Except where the photographer has provided explicit consent, only Creative Commons-licensed images will be stored or used. Where a license is not specifically stated by the photographer (e.g. in the case of an entry in an iNaturalist dataset), the project will assume that the photograph is licensed as 'All Rights Reserved' and will be treated as such.

#### Te ako mīhini - Machine learning

Computer-vision techniques will be investigated for identifying and comparing individual seals.

The exact methodology will be determined through experimentation, but may include image embeddings, metric learning, similarity-based retrieval, open-set recognition, and uncertainty estimation.

#### Te arotake ā-tangata -Human review

Machine-learning predictions will not automatically be treated as ground truth.

Where a model is uncertain, photographs can be referred to authorised human reviewers who can accept, reject, or flag a proposed identification.

The decision, evidence, and relevant model information will be retained as part of the research record.

---

## Te Tiriti o Waitangi me te rangatiratanga raraunga - Te Tiriti o Waitangi and data sovereignty

This project is being developed in **Aotearoa New Zealand**, and therefore operates within a research environment shaped by **Te Tiriti o Waitangi** and by longstanding Māori relationships with whenua, moana, taonga, and mātauranga.

The project does not assume that all wildlife data are Māori data. However, it recognises that the collection, interpretation, storage, and reuse of environmental and biological information can involve relationships and interests extending beyond the individual researcher or organisation holding the data.

Where the project involves data, knowledge, places, or research relationships in which Māori have rights and interests, those interests must be considered in the governance of the research.

Māori Data Sovereignty provides an important framework for thinking about these responsibilities. Te Mana Raraunga identifies principles including **rangatiratanga** (authority and self-determination), **whakapapa** (relationships and context), **whanaungatanga** (obligations), **kotahitanga** (collective benefit), **manaakitanga** (reciprocity and respect), and **kaitiakitanga** (guardianship).

These principles inform the project's approach to data governance, particularly around questions of:

* who has authority over data;
* where data are stored;
* who may access and reuse them;
* how provenance and context are preserved;
* how future uses of data are considered;
* who benefits from research;
* how relationships with communities and knowledge holders are maintained; and
* how data are protected from inappropriate or harmful use.

The project therefore aims not simply to make data **FAIR** (findable, accessible, interoperable, and reusable), but to recognise that openness is not automatically appropriate in every context. FAIR principles can be considered alongside CARE principles and Māori Data Sovereignty, which place greater emphasis on people, purpose, collective benefit, and Indigenous authority.

Any future research involving Māori data, mātauranga Māori, or Māori communities would require appropriate engagement, governance, and ethical consideration rather than being treated as a straightforward extension of the existing technical system.

---

## He kaitiaki te rangahau - Research stewardship

The project treats data stewardship as part of the research itself rather than as an administrative task performed after the technical work is complete.

This includes consideration of:

* **provenance**: where data originated and how they have been transformed;
* **rangatiratanga**: who has authority to determine how relevant data are used;
* **kaitiakitanga**: how data and associated knowledge are protected and cared for;
* **manaakitanga**: whether the research respects the people and communities connected to the data;
* **future use**: what consequences may arise if data are retained, shared, or reused;
* **licensing**: whether photographs may legally and ethically be retained and reused;
* **security**: who can access research data; and
* **reproducibility**: whether future researchers can understand how conclusions were reached.

This is particularly important for a project intended to potentially persist beyond its original developer.

A long-term research resource should not depend upon one person's memory or assumptions about why a particular photograph was collected, how an individual seal was identified, or why a particular item of data was retained.

---

## He hua mō wai? - Who is the research intended to benefit?

The immediate beneficiary of the project is scientific understanding: the system is intended to provide a tool for investigating individual-level wildlife observations.

Potential longer-term benefits could include:

* improved understanding of leopard-seal occurrence;
* better linking of observations collected by different observers;
* more efficient wildlife identification;
* reproducible methods for photographic wildlife re-identification;
* open-source computational methods where appropriate; and
* a research platform that can support future ecological studies.

However, potential benefit must be considered alongside potential harm.

The project therefore does not assume that making every dataset, location, or prediction publicly available is necessarily the appropriate outcome. Decisions about access and reuse should take into account licensing, ecological sensitivity, privacy, data sovereignty, and the interests of relevant rights holders and communities.

---

## Te tikanga rangahau - Research principles

The project aims to follow several principles from its earliest stages.

#### Whakapapa – Provenance and context

Research data should retain information about their origin, relationships, and history.

#### Rangatiratanga - Authority and self-determination

Where communities or knowledge holders have rights and interests in data, their authority over those data should be recognised.

#### Kaitiakitanga -Guardianship

Data should be stored, protected, and reused in ways that support responsible long-term stewardship.

#### Manaakitanga – Respect and reciprocity

Research should respect the people, communities, knowledge, and environments connected to it.

#### Kotahitanga - Collective benefit

Where appropriate, research should seek outcomes that provide meaningful benefit beyond the individual researcher.

#### Reproducibility

Research decisions, datasets, models, and experiments should be documented sufficiently for future researchers to understand and, where appropriate, reproduce the work.

---

## He aha ngā hua ka puta? - What are the expected outcomes?

The initial development stage is expected to produce:

* a structured research database;
* a reproducible image-ingestion pipeline;
* documented image provenance;
* a curated collection of permitted research images;
* a catalogue of identified individual seals;
* an initial individual-identification model;
* methods for evaluating identification performance;
* a human-review workflow;
* versioned machine-learning datasets;
* documented data-management policies; and
* a foundation for future ecological research.

The goal is to establish a robust technical and research foundation from which specific, testable research questions can be investigated.

---

## Kei hea te kaupapa e haere ana? - Where could the project go?

The current system is intended to become a research platform rather than an endpoint in itself.

Future research could investigate questions such as:

* How reliably can individual leopard seals be re-identified from photographs taken under different conditions?
* How should a system respond when presented with an individual it has never previously encountered?
* How can uncertainty in wildlife re-identification be measured?
* How can human expertise be incorporated into machine-learning systems?
* Can visual identification be combined with temporal and geographical information to improve ecological inference?
* How might individual-level photographic observations contribute to longer-term monitoring?

A future postgraduate research project could therefore use the existing software and dataset as infrastructure while addressing a clearly defined scientific question.

---

## Te ara whakamua – From personal project to research programme

The project currently exists as an independent endeavour.

If the system develops to a sufficient level of maturity, it may provide a foundation for formal university research, potentially at postgraduate level.

Any transition into formal research would involve:

- Refining the research question, 
- Conducting a systematic review of relevant literature,
- Establishing appropriate research governance, 
- Developing relationships with relevant researchers and knowledge holders, 
- And defining a methodology capable of producing scientifically meaningful and reproducible results.

Instead of assuming that the current project has already established the answers to these questions, the intention is to build the infrastructure needed to **ask better questions**.

---

## Te wā o nāianei - Current status

The project is currently in its initial development stage.

Current work is focused on:

* database architecture;
* image ingestion;
* data provenance;
* image storage;
* individual-seal records;
* machine-learning infrastructure; and
* research data-management policies.

The software and policies will evolve as the project develops and as new evidence, technical requirements, and research relationships emerge.

---

## Ngā tuhinga me ngā kaupapa here - Documentation and policies

The Wiki contains practical documentation explaining how the project works.

Formal policies will be maintained in the repository under `docs/policies/` and are version-controlled alongside the software.

These will include:

* **Data Provenance**
* **Data Retention and Deletion**
* **Data Archival**
* **Image Licensing**
* **Dataset Versioning**
* **Human Review**
* **Data Governance**
* **Research Reproducibility**

These policies are intended to evolve as the project's scope and governance requirements develop.

---

## Footnotes & clarifications

#### Te ingoa Māori o te popoiangore - The Māori terminology for leopard seals

This project uses *popoiangore* as its primary Māori name for leopard seal.

There are <cite><a href="https://www.leopardseals.org/fact-sheet/#:~:text=M%C4%81ori%20names">several Māori names</a></cite> documented for the leopard seal (*Hydrurga leptonyx*), including popoiangore, poipoiangore, poipoiangori, popoikore and rāpoka/rāpako. Their use varies across historical sources, regions and dialects.

At this stage, this project uses popoiangore as its primary Māori name for the leopard seal.

This choice is made for consistency rather than because popoiangore is considered the only correct Māori name. In particular, <cite><a href="https://maoridictionary.co.nz/search?keywords=popoiangore">Te Aka Māori Dictionary</a></cite> explicitly defines popoiangore as the leopard seal (Hydrurga leptonyx), providing a clear contemporary reference for the project's general terminology. Other documented names are retained as recognised variants and are not treated as incorrect.

The choice also avoids introducing unnecessary ambiguity into a project concerned with identifying individual animals. Rāpoka, for example, has historical documentation as a leopard-seal name but is also currently defined by Te Aka as a name for the New Zealand sea lion (*Phocarctos hookeri*).

Regional terminology remains important. Contemporary sources use forms such as rāpako and popoikore for leopard seals in southern Aotearoa, while historical sources document different forms in northern and southern contexts.

The project does not attempt to collapse these names into a single supposedly universal Māori term. Where a particular name occurs in a source, observation, historical record, or contribution from a relevant community, the terminology used in that context should be preserved as part of the provenance of the information.

**The project's default terminology is therefore:**

> **Popoiangore - leopard seal (Hydrurga leptonyx)**

**while recognising that the linguistic history of the species in Aotearoa is more diverse than this single project convention suggests.**

