<!--

author:   Britta Petersen
email:    info@fdm.uni-kiel.de
version:  0.1.0
language: en
narrator: UK English Female

icon:     images\logo_cau-norm-en.png

logo:     

link: https://raw.githubusercontent.com/RDM4CAU/Intro-to-RDM/refs/heads/main/cau-style.css

comment:  Research Data Management (in Archaeology): Some Principles and Challenges

-->

# Research Data Management: Some basic Principles

<script input="button">
alert("Disclaimer: Please note that you are leaving the CAU net once you open this presentation in your browser. This presentation includes links to other third party websites and services. These sites are not under our control. RDM@CAU is not responsible for the content of linked third party websites. Please be aware that the security and privacy policies on these sites may be different than CAU policies. Please read third party privacy and security policies closely.")

"Disclaimer"
</script>

>**Britta Petersen**
>
>Central Research Data Management, Kiel University
>
>
> If you need help, feel free to ask us any questions:
>
> [info@fdm.uni-kiel.de](mailto:info@fdm.uni-kiel.de)
>
> ____________________________________________
>
> ![ccby](images/logo_ccby.png) This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/) with exception of the used material from other copyright holders.

<div style="page-break-after: always;"></div>

## Please be nice!

<!--- 1 min --->


<div style="float:left; width:60%;">
  <p>

* Please let us hear each other out

* Draw attention to yourselves when you want to ask or say something

* Please do not do anything on the side

* Please contribute actively

* Please allow mistakes -> positive culture of mistakes.

</p>


</div>

<div style="float:right; width:40%;">
  <img src="images/deco_benice.jpg" alt="figures hugging">
    <sub style="text-align: right;">Source: Pixabay</sub>
</div>

<div style="page-break-after: always;"></div>

## Goals today

<!--- 1 min --->

At the end of the session we should be able to...

<div style="float:left; width:60%;">
  <p>

- explain the relevance of research data management;
- explain what research data is and describe different types and characteristics of archaeological research data;
- recall some key RDM principles and the research data lifecycle;
- identify challenges and discuss approaches to sustainable archaeological research data management.
- identify challenges and discuss approaches to sustainable archaeological research data management.

</p>

</div>

<div style="float:right; width:30%;">
  <img src="images/icon_bullseye.png" alt="icon_bullseye">
  <sub><span style="text-align: right;">Creator: Cleo Michelsen</span></sub>
</div>

<div style="page-break-after: always;"></div>

## Agenda

<!--- 1 min --->

Let us have a look at our workload for today:

<div style="float:left; width:60%;">
  <p>

- RDM and (archaeological) research data
- Why manage research data?
- Key principles: Good Research Practice, FAIR and Open Data
- Research data lifecycle
- Little data experiment
- Wrap up

</p>

</div>

<div style="float:right; width:30%;">
  <img src="images/icon_working.png" alt="icon_working">
  <sub><span style="text-align: right;">Creator: Cleo Michelsen</span></sub>
</div>

<div style="page-break-after: always;"></div>

# Research data management

<!--- 10 min --->

>__Let's get started!__
>![image](images/icon_fdm-lehre.png)<!--
style="width: 20%; max-width: 800px; float:right"
title="working"
onclick="alert('working');"
-->
>**What are we talking about?**

### Definition

{{0-3}}
****************

What is research data management?
---
****************

{{1-3}}
****************
> ‘Research data management is an explicit process covering the creation and stewardship of research materials to enable their use for as long as they retain value.’
>
>[DCC Glossary](https://www.dcc.ac.uk/about/digital-curation/glossary#R)

****************

{{2-3}}
****************
> ‘Research data management (RDM) [has] the common goal of making research data
>
>- accessible,
>- reusable and
>- verifiable
>
>in the long term and independent of particular people.’
>
>[forschungsdaten.info](https://forschungsdaten.info/)

******************

### Key Questions in RDM

> - Where do you store data?
> - How do you organise your data?
> - How do you document data?
> - How do you organise collaboration on data?
> - How do you ensure data integrity and the quality of your data?
> - How do you ensure interoperability?
> - How do you enable reuse?
> - How do you ensure long-term preservation?
> - What legal considerations, if any, need to be taken into account?
> - What ethical considerations, if any, need to be taken into account?

### Why to care?

<!--- 15 min --->

{{0}}
****************

><big>Movie time! 📽️😀</big>
>
>---
>__Let's discuss!__
>
>While watching the movie, think about similar situations in archaeology. Can you think of any similar problems in your field of research?
>
>Research data management is a lot of work! What do we gain from investing time and effort in research data management?
>
>- What are the benefits for individual researchers?
>- What are the benefits for research communities?
>- What are the benefits for future research?

****************

---

<iframe width="100%" src="https://www.youtube.com/embed/66oNv_DJuPc
" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

<div style="page-break-after: always;"></div>

## What is research data?

<!--- 15 min --->

> _‘The term “research data” generally refers to all kinds of (digital) data that represent the result of scientific work or that serve as a basis for such work. Research data is generated using a wide variety of methods, such as measurements, source research or surveys. Therefore, it is always subject- and project-specific.’_
>
>[Uni Giessen](https://www.uni-giessen.de/ub/en/resteach/researchdata#anchor_what-is-research-data)

### Examples for research data

{{0-1}}
***************

![Bild](images/deco_researchdata.png) <!-- width="450px" align="right" -->

- Sensor readings
- Images and scans
- Survey responses
- Field notes, laboratory and observation notes
- Physical probes
- Laboratory measurements
- Transcripts of documents or interviews
- Audio and video recordings
- Computer code, analysis scripts, algorithms and trained models
- Simulation inputs and outputs
- Geographic and remote-sensing data
- Genetic or protein sequences
- Annotated bibliographies
- Documentation, codebooks, data dictionaries, and README files
- ...

>[!NOTE] Everything, you use for your research can be research data!

***************

{{1}}
***************

>[!Note]**It makes sense to consider which of the pieces of information you use for research should actually be described as research data!**
>
>- Are publications research data?
>- Is code research data?

****************

<div style="page-break-after: always;"></div>

### Categories of research data

{{0-1}}
*******************

>[!Note] Managing data means organising and categorising it.

---

<!-- width="90%" -->

```ascii
                                       POSSIBLE RESEARCH DATA CATEGORIES
                                                     │
  ┌────────────────┬────────────────┬────────────────┬─────────────────┬────────────────┬────────────────┬
  │                │                │                │                 │                │                │
📚 SOURCE      📄 FORM        📁 DATA TYPE    🧪 GENERATION     ⚙️ PROCESSING   📊 APPROACH     🔓 SENSITIVITY/
  │                │                │              METHOD            STAGE              │            OPENNESS
  │                │                │                │                 │                │                │
  ├ Primary        ├ Structured     ├ Textual        ├ Observational   ├ Raw            ├ Quantitative   ├ Open
  └ Secondary      ├ Semi-          ├ Numerical      ├ Experimental    └ Processed      ├ Qualitative    ├ Restricted
                   │ structured     ├ Visual         ├ Simulation                       └ Mixed          └ Closed
                   └ Unstructured   ├ Audio                                               Methods
                                    ├ Spatial /
                                    │ Geospatial
                                    └ Temporal

```

---

>Research data can be categorised in various ways. There is no "one right solution".
>
>**-> Develop a system that fits your needs. It does not have to be perfect. Any system is better than  no system!**

*******************

{{1}}
*******************
>[!IMPORTANT] Research data can be classified from different perspectives and according to several dimensions.
> A dataset is not defined by a single characteristic. Different classification dimensions can describe different aspects of the same data.

---

Example:
---

<!-- width="100%" -->
``` ascii
A digital record of an excavated archaeological feature, including its description, 
photographs, measurements and spatial coordinates.

│
├── 📚 Source:          Primary
├── 📄 Form:            Semistructured
├── 📁 Data Type:       Textual, visual, spatial
├── 🧪 Generation:      Observational
├── ⚙️ Processing:      Processed
├── 📊 Approach:        Qualitative and quantitative
└── 🔓 Sensitivity:     Potentially Restricted
```

<small>Source: Adapted from [CASRAI Editorial Board (2026), Types of Research Data: A Taxonomy for Data Management Planning, licensed under CC BY 4.0.](https://casrai.org/guides/types-of-research-data) and [Hassan, M. (2026, June 28). Research Data – Definition, Types, Examples and Best Practices. Research Method.](https://researchmethod.net/research-data/)</small>

*******************

### What kind of data do you manage?

<!--- 10 min --->

>[!NOTE] So, let me know what kind of research data are you actually working with?
>
>Collect as many examples as possible.
>
>Try to sort your examples into categories. Use above mentioned categories or define different ones.
>
>Where do you see some major challenges that a research team needs to address to ensure that the data remains understandable, accessible and reusable?

### Archaeological Research Data

{{0-1}}
*******************

>'Data in archaeology can include the name or category of an artifact (e.g., “Clovis point”), the density of potsherds on the surface of a site (10 sherds per square meter), the average distance between a site and its nearest contemporary neighbouring site, the invasiveness of retouch on a stone tool, the order of design motives on a pot, or the date of a wooden artifact in years B.C. It can include the spatial provenience of a flake on XYZ coordinates or the stratigraphic context of a sherd (layer 6 in square 4). It can also include practical or methodological information, such as the mesh size of screens used in excavation, the volume of earth excavated, the number of person-hours per hectare of fields surveyed by walking crews (survey intensity), or evidence of such processes as erosion and deposition on a site.'
>
>-- What Are Data? Archaeological Measurements. In: Jochim, M.A., Dickens, R.S. (eds) The Archaeologist’s Laboratory. Interdisciplinary Contributions to Archaeology. Springer, Boston, MA. https://doi.org/10.1007/0-306-47654-1_2, (2002).

*******************

{{1-2}}
*******************

>[!NOTE] Archaeological data are...
>
>1. **Heterogeneous**: They differ in terms of format, structure, origin, informative value, and processing status.
>
>2. **Contextual**: A dataset is not readily understandable. It requires information about its origin, context, collection, and interpretation.
>
>3. **Relational**: A find, a discovery, a site, an excavation, and a scholarly interpretation are related to one another in various ways.

---

*******************

{{2}}
*******************
Some general challenges
---

| Challenge | Guiding question |
|---|---|
| Data heterogeneity | How do we deal with different data types, formats and structures? |
| Context and documentation | How can we preserve the meaning of archaeological data? |
| Interoperability | How can data from different projects and institutions be connected? |
| Data quality | How do we ensure that data are reliable and understandable? |
| Long-term preservation | How can we ensure that data remain accessible in the future? |
| Legal and ethical aspects | What can and should be published? |
| Sustainability | Who is responsible for maintaining data and infrastructure? |

*******************

## Good Research Practice

<!--- 10 min --->

>[!IMPORTANT]**Good Research Practice (GRP)** provides the foundation for responsible and transparent research.
>**Research data management is part of Good Research Practice!**

---

| GRP Key Aspect    | Common requirements with RDM                                       |
| :----------------- | :----------------------------------------------------------------- |
| **Transparency**   | {1}{Document research methods, decisions and workflows.}           |
| **Integrity**      | {2}{Ensure that data are not manipulated or selectively reported.} |
| **Traceability**   | {3}{Make data collection, processing and analysis understandable.} |
| **Responsibility** | {4}{Respect legal, ethical and disciplinary requirements.}         |
| **Accountability** | {5}{Acknowledge sources, contributions and responsibilities.}      |

## Open Science

{{0-1}}
***************
>[!IMPORTANT] Open Science is a movement that has developed in many fields of research in recent years. Its significance is regarded as increasingly important, particularly with regard to the credibility of science. Its aim is to make research findings freely and easily accessible and to increase the transparency of research.

Key features include, among other things:

- Open Access
- Open Data
- Open Source Software
- Open Educational Resources
- Citizen Science

> Open Science principles and requirements are similar to the principles of research data management in many respects, but there are also significant differences.

---

************

{{1-2}}
*************
5-Star Open Data 
---

<iframe src="https://5stardata.info/en/" width="100%" height="600" style="border:none;">
</iframe>

*********

{{2}}
*********
>[!NOTE] Quick Search: Do you know any relevant CAU guidelines on Research Integrity, Open Science topics or Research data management? Where do you find the guidelines?
*********
## FAIR Data Principles

<!--- 15 min --->

{{0-1}}
****************

<div style="width:50%;">
  <img src="images/comic_fair.jpg" alt="targets">
  <sub><span style="text-align: right;">Illustration: Patrick Hochstenbach in Engelhardt, Claudia et. al. (2021)</span></sub>
</div>

****************

{{1-2}}
> An important goal in research data management is to keep data reusable in the ~~long term~~ and ~~independent of individuals~~.
>
>Guiding principles are the
>**F**
>**A**
>**I**
>**R**
>principles.

<div style="page-break-after: always;"></div>

{{2}}
>**F**indable

{{3-4}}
****************
The first step in (re)using data is to find them. Metadata and data should be easy to find for both humans and computers. Machine-readable metadata are essential for automatic discovery of datasets and services, so this is an essential component of the FAIRification process.

F1. (Meta)data are assigned a globally unique and persistent identifier

F2. Data are described with rich metadata (defined by R1 below)

F3. Metadata clearly and explicitly include the identifier of the data they describe

F4. (Meta)data are registered or indexed in a searchable resource

***************

{{2}}
>**A**ccessible

{{4-5}}
***********************
Once the user finds the required data, the user needs to know how data can be accessed, including authentication and authorisation.

A1. (Meta)data are retrievable by their identifier using a standardised communications protocol

A1.1 The protocol is open, free, and universally implementable

A1.2 The protocol allows for an authentication and authorisation procedure, where necessary

A2. Metadata are accessible, even when the data are no longer available

******************

{{2}}
>**I**nteroperable

{{5-6}}
**********************
The data usually needs to be integrated with other data. In addition, the data needs to interoperate with applications or workflows for analysis, storage, and processing.

I1. (Meta)data use a formal, accessible, shared, and broadly applicable language for knowledge representation.

I2. (Meta)data use vocabularies that follow FAIR principles

I3. (Meta)data include qualified references to other (meta)data

**********************

{{2}}
>**R**eusable

{{6-7}}
***************
The ultimate goal of FAIR is to optimise the reuse of data. To achieve this, metadata and data should be well-described so that they can be understood, replicated and/or combined in different settings.

R1. Meta(data) are richly described with a plurality of accurate and relevant attributes

R1.1. (Meta)data are released with a clear and accessible data usage license

R1.2. (Meta)data are associated with detailed provenance

R1.3. (Meta)data meet domain-relevant community standards

---
<small>
Wilkinson, M. D. et al. (2016). The FAIR Guiding Principles for scientific data management and stewardship. Scientific Data, 3, 160018. https://doi.org/10.1038/sdata.2016.18
</small>
**************

{{7-8}}
***************
> [!NOTE] So, what do your think: FAIR = OPEN?

**************

{{8}}
***************
> [!NOTE] Always try to bear the FAIR principles in mind when handling your data!
>
>FAIR does **not** mean that every dataset must be openly downloadable. Restricted data can still be FAIR when its metadata is findable and the conditions for legitimate access are clearly described (Wilkinson et al., 2016).
>
>A useful principle is:
>
>Make data as open as possible and as restricted as necessary.

**************

<div style="page-break-after: always;"></div>

## Research Data Lifecycle

<!--- 15 min --->

{{0-1}}
************

<!-- style="width:50%" -->
``` ascii

                   RESEARCH DATA LIFECYCLE


          +-----------+                 +-----------+
          | 1. PLAN   |                 | 2. COLLECT|
          |           | +-------------> |           |
          +-----+-----+                 +-----+-----+
                ^                             |
                |                             v
          +-----+-----+                 +-----+-----+
          | 6. REUSE  |                 | 3. PROCESS|
          |           |                 | & ANALYZE |
          +-----+-----+                 +-----+-----+
                ^                             |
                |                             v
          +-----+-----+                 +-----+-----+
          | 5. ARCHIVE|<----------------| 4. PUBLISH|
          |           |                 | & SHARE   |
          +-----------+                 +-----------+


```
******************

{{1-2}}
************

> [!IMPORTANT] **1. Plan**
>**Plan data management before data collection begins.**
>
> - Develop a study design and determine which data will be created or reused.
> - Define documentation standards and naming conventions.
> - Assess legal and ethical requirements, including consent and access restrictions.
> - Plan storage, backup, file formats and long-term preservation. -> write a data management plan (DMP)
> - Plan and prepare consent process for data sharing and publication.

**FAIR reflection**: What should be planned so that the data can later be found, accessed, integrated and reused?

************

{{2-3}}
************
> [!IMPORTANT] **2. Collect or generate**
> **Collect data consistently and preserve their context while it is still known.**
>
> - Use validated instruments, standardised procedures and controlled vocabularies.
> - Document observations, field conditions, methods and deviations.
> - Assign identifiers consistently
> - Record relevant provenance information.
> - Obtain necessary permissions for data collection and future sharing.
> - Create regular backups and distinguish between raw and processed data.

**FAIR reflection**: What metadata are necessary to understand the data independently of the person who collected them?

************

{{3-4}}
************
> [!IMPORTANT] **3. Process & analyse**
> **Preserve raw data and document every meaningful processing step. Enrich metadata.**
>
> - Digitize, transcribe, or translate data where necessary
> - Validate, clean and anonymise data if required.
> - Retain scripts, parameters, software versions and coding decisions.
> - Document the relationship between raw, processed and analysed data.
> - Describe the data and prepare for long-term preservation.
> - Back up data

************


{{4-5}}
************
> [!IMPORTANT] **4. Publish and share**
> **Determine what can be shared, with whom, under which conditions and through which repository.**
>
> - Prepare datasets and accompanying documentation.
> - Select an appropriate licence or an explicit access regime.
> - Define access restrictions and publication or embargo periods.
> - Publish data or metadata through a suitable repository or archive.

**FAIR reflection**: Can others discover the data, understand the access conditions and reuse it?

************

{{5-6}}
************
> [!IMPORTANT] **5. Archiving**
> **Choose an archive in line with legal obligations and disciplinary requirements.**
>
> - Select suitable, preferably well-documented and open file formats.
> - Migrate data and media when necessary.
> - Create preservation copies and perform integrity checks.
> - Preserve metadata, documentation, licences and provenance information.
> - Assign persistent identifiers and define responsibility for the archive.

**FAIR reflection**: Will metadata, documentation and access information remain available even if the data or the original system no longer do?

************

{{6}}
************
> [!IMPORTANT]**6. Re-use**
>**Enable future reuse while respecting licences, rights and context.**
>
> - Assess the provenance and quality of reused data.
> - Check licences and access conditions.
> - Cite and acknowledge the original source.
> - Combine or compare data (with reference to their respective context).
> - Use data in teaching and learning
> - Feed experiences and corrections back into data documentation.

**FAIR reflection**: Is sufficient context available to understand the data, assess their limitations and reproduce or build upon earlier work?

************

## CARE Principles

{{0-1}}
************
>Archaeological research may involve data relating to Indigenous peoples, their ancestors, cultural heritage, traditions or knowledge.
>
>- CARE focusses people and purpose
>- FAIR focusses mainly data reuse

---

************

{{1}}
************
>The **CARE** principles encourage us to consider:
>
>- **C**ollective Benefit: Who benefits from the collection, analysis and publication of archaeological data?
>- **A**uthority to Control: Who should have a say in how data relating to Indigenous communities, ancestral remains or cultural heritage are accessed and used?
>- **R**esponsibility: How can researchers and institutions involve relevant communities and respect their interests?
>- **E**thics: Are there cultural, spiritual, legal or ethical reasons to restrict access or reuse?
>
>Community involvement is project-specific and should occur before publication, ideally during planning.

---
************

{{3}}
************
> **Discussion**
>
> - How do you manage community involvement?
> - Should all archaeological research data be openly accessible?
> - Who should be involved in deciding which data can be shared and under what conditions?

---

<small>
Global Indigenous Data Alliance (GIDA): CARE Principles for Indigenous Data Governance (2019), https://www.gida-global.org/care

Carroll, S. R. et al. (2020): The CARE Principles for Indigenous Data Governance. Data Science Journal, 19(1). https://doi.org/10.5334/dsj-2020-043

</small>

************

## Little Data Experiment

<!--- 20 min --->

Let us conduct a little experiment.
---

Find the following dataset:
[Stolpersteine in Kiel.](https://opendata.schleswig-holstein.de/v2/dataset/stolpersteine-in-kiel?q=stolpersteine+kiel&tab=overview)

1. **Assess the dataset**:
- Does the dataset meet the criteria for open data?
- Is the dataset FAIR?
- How do you assess the quality of the data?

---

Imagine we were a research team investigating the Stolpersteine in Kiel. We are using the dataset above.

2. **Expand the dataset** [Stolpersteine in Kiel.](https://opendata.schleswig-holstein.de/v2/dataset/stolpersteine-in-kiel?q=stolpersteine+kiel&tab=overview) by adding information on the sex or gender of the individuals for 10 existing entries, where possible.

<br>
**Take notes on the following points**:

- What method did you use?
- How did you collect the information?
- Suppose we wanted to merge the new data generated by the groups. What should we agree on beforehand?

## RDM Landscape

<!--- 5 min --->

Who supports Research Data Management?
---

| Level         | Examples                                      | What do they contribute                                           |
| ------------- | --------------------------------------------- | ----------------------------------------------------------------- |
| International | [Research Data Alliance (RDA)](https://www.rd-alliance.org/)                  | Community-driven recommendations and standards                    |
| European      | [European Open Science Cloud (EOSC)](https://eosc.eu/)            | Federated research data and service, Open Science promotion, infrastructure, training                |
| National      | [Nationale Forschungsdateninfrastruktur (NFDI](https://www.nfdi.de/) | Federated research data and service infrastructure                |
| Disciplinary  | [NFDI4Objects](https://www.nfdi4objects.net/)                                  | Research data services for material and heritage-related research |
| Regional      | [Landesinitiative zum Forschungsdatenmanagement in Schleswig-Holstein (FDM.SH)](https://fdm-sh.de/)          | Advice, exchange, training, shared infrastructure                 |
| Institutional | [CAU Central Research Data Management](https://www.uni-kiel.de/en/university/areas-of-activity/digital-transformation/research-data-management)                                        | Research data services, advice, training                          | 

## Wrap up

<!--- 2 min --->

Take-home messages
---

**Context matters**: Archaeological data cannot be understood without information about their origin, context, documentation and interpretation.

**You are probably the first person who wants to reuse your data. Take care of your data!**

**Data management starts early**: Planning, documenting and organizing data throughout the research process is essential for their quality and future reuse.

**FAIR is a shared responsibility**: Making data findable, accessible, interoperable and reusable requires appropriate methods, standards, infrastructures and collaboration.

Final question
---

What is one thing you would like to start doing or to change in your own research data management practice?

## Thank you!

>[!IMPORTANT] Thank you very much for your attention!
>Please take care of your data! :-)