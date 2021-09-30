## 20210923
**Biweekly Meeting: Thursday (0900 BST = 0800 UTC = 1330 IST)**
  
> "You can't be passionate unless you are optimistic." -PMR

### Agenda 
@GY hopes to join me in Cambridge, so please everyone try to be present
We'll include:
- welcome back to alumni @Vaishali Arora @israel ebhohimen @Rahul Arora - you have always been welcome
- docanalysis
- creation of dictionaries (maybe in Python)
- pyami progress on sections
- scientific review (crops)
- introduction of imageanalysis for terpene synthase diagrams (@Sagar Jadhav and @Anuv to create small corpus of papers
- pygetpapers text and refactoring

#### Attendees
- PMR
- Gita
- Sagar
- Ayush
- Shweata
- Anuv (NIPGR)
- Ankit (NIPGR)
- Utkarsha (NIPGR)
- Rahul Aurora
- Rageshwari (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Anam (KARYA)

### Introductions
- Rahul Aurora will be joining the project (interested in querying and mining large amounts of scientific literature as a part of his research)

### Logistics
- Discussion with KARYA interns regarding their workload.
- Clarification regarding formal joining of KARYA interns and NIPGR interns. 

### scientific review (crops) & creation of dictionaries
- Discussion regarding the current progress for each plant
- For each species the data collected needs to be structured in the following format:  

| genus  | species | tps_name  | gene_id | functional_annotation  | synthase_class |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Citrus  | sinensis  | CsTPS01  | CISIN_1g021595mg  | caryophyllene synthase  | Monoterpene synthase  |

### `pyami`
**Current status: pre-Alpha**
- General discussion on sections
- Troubleshooting Shweata's py4ami installation (pip cache error)

### imageanalysis
- Review corpus for imageanalysis collected by @Sagar
- Review tesseract unit test results by @Anuv
- Discussion on strategies of handling complex images
 

***

## 20210927
**Biweekly Meeting: Monday (0900 BST = 0800 UTC = 1330 IST)**

### Agenda 

- availability of week (PM-R has visitors - may have limited times)
- attendance and standup review ✓
- corpora ✓
    - @Anam Anjum Camellia + Tomato 
    - @Anjali Shekhawat Mentha + Citrus
    - @Prachi Singh Zea
    - @Rageshwari Singh Vitis
- docanalysis ✓
- dictionaries
- `pyami`
    - brief update
        - implementation of cproject and ctree
        - sections , written to disk
        - TODO searching within sections
        - plant to release new version TUESDAY
- `pygetpapers`
    - brief update of any new features
    - plan for code meeting (maybe Tuesday)
- `imageanalysis` (probably very brief at this stage)
- outreach: PMR is talking in 8 days about ontologies. Would like slides on:
    - docanalysis => dictionaries including multilinguality
    - ami3 => fullDataTable
- CODE REVIEW TUESDAY 2021-09-29 0900 BST == 0800 UTC == 1330 IST

#### Attendees
- PMR
- Gita
- Sagar
- Ayush 
- Shweata
- Anuv (NIPGR)
- Ankit (NIPGR)
- Utkarsha (NIPGR)
- Rageshwari (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Anam (KARYA)

### corpora
- @Anam Anjum Camellia + Tomato: review of dictionary by Anam for Camellia sinensis 
- @Anjali Shekhawat Mentha + Citrus: Internet connection issues; reviewed wikipage and dictionary
- @Prachi Singh Zea mays: review of dictionary by Prachi for Zea Mays.
- @Rageshwari Singh Vitis vinifera: Internet connection issues; reviewed wikipage and dictionary

### dictionary
- 1 dictionary per crop TPS
- **create a communal enzyme name wiki**

### `docanalysis`
- @Ankit to join @Shweata in developing `docanalysis`
- Alpha testing by @Ankit
- New channel created on Slack: #docanalysis to cater to its development

### `ami3` 
- debugging of `java.lang.NullPointerException` error  

***

## 20210930
**Biweekly Meeting: Thursday (0900 BST = 0800 UTC = 1330 IST)**

### Agenda 
Not in order:
- review of standups (@Sagar) and future commitments (PMR fragmented next week)
- any MAJOR communal blockers (e.g. recent ami3 fail (@Sagar)
- replacement KARYA (@GY)
- review of corpora and plantTPS dictionaries (@Sagar Jadhav and dictionary owners) @Anam @Anjali @Prachi @Rageshwari and any examples of searches.
  - Camellia sinsensis
  - Tomato
  - Zea mays
  - Mentha
  - Citrus
  - Vitis
- review of non-plant dictionaries:
  - TPS prefixes e.g. zm
  - enzyme names (e.g. linalool snthase). Possible synonyms
- `pygetpapers plugins (@Ayush) (brief, 10 mins)
- pyamidict TestDrivenDevelopment review (@PMR) (< 10 mins)
- pyami brief update (@PMR)
- docanalysis (@Shweata and @Ankit)
  - what happens with the microcorpus<pyami>/py4ami/resources/projects/liion4


#### Attendees
- PMR
- Gita
- Sagar
- Shweata
- Ankit (NIPGR)
- Anuv (NIPGR)
- Utkarsha (NIPGR)
- Anam (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Rageshwari (KARYA)

### Ontology Talk
- PMR talked about his plans for the upcoming ontology talk at the [Workshop on Ontologies for Materials-Databases Interoperability(OMDI2021)](https://liu.se/en/research/omdi2021)
- Quick review of the work being done at [schema.org](https://schema.org/)

### TDD
- PMR demonstrated the use of TDD workflow

### Review of plantTPS dictionaries
- Karya interns presented their progress with scoping exercise
- Sagar cleared doubts that some of the karya interns were facing regarding
- General discussion regarding progress and planning
- We reviewed some non plant dictionaries

### replacement KARYA intern
- Gita confirmed that we would NOT have a replacement intern, and we would proceed with 4 KARYA interns.
 