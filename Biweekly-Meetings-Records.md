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
 

***

## 20211004
**Biweekly Meeting: Monday (0900 BST = 0800 UTC = 1330 IST)**

### Agenda 
- PeterMR has a presentation on Tuesday on Ontologies and would like to present some of our work. I'm looking for:
  - a simple TPS dictionary with Wikidata links. Don't mind which. The message is that it is easy to create this for each project
  - a demo of phrase extraction for a dictionary
  - any searches done with TPS dictionaries
- management
  - attendance problems
  - standups and any general problems
- welcome to NIPGR interns:
  - @Anuv is working on image analysis.
  - @Ankit Lade is working on ... NLP
  - @Utkarsha Pande - to be discussed
- If any of these have Wikipages please report them.
- TPS dictionaries (I would like to show a working one). @Sagar Jadhav to review
  - @Anam Anjum
  - @Anjali Shekhawat
  - @Prachi Singh
  - @Rageshwari Singh
- non-plant dictionaries
  - enzyme names
  - plant prefixes
- pygetpapers @Ayush Garg overview of plugins and issues (not coding details)
- pyamidict @Peter Murray-Rust Test-Driven-Development overview and relevance for:
  - code
  - dictionary creation/editing
  - dictionary validation
  - corpus validation
- docanalysis @Shweata @Ankit
  - generation of terms

#### Attendees
- PMR
- Gita
- Sagar
- Ayush
- Shweata
- Ankit (NIPGR)
- Anuv (NIPGR)
- Utkarsha (NIPGR)
- Anam (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Rageshwari (KARYA)


### Management 
- It is crucial to provide daily stand-ups as it keeps everybody on the same page - that's how we effectively collaborate online.
- In the semi-publicly available standup spreadsheet add your daily work in the following format:

| What I've done  | What I'm planning to do | What's blocking me  |
| ------------- | ------------- | ------------- |
| Created a dictionary of Zea Mays TPS Genes  | Adding the dictionary to `crops` repository  | lack of understanding of how git works  |
- The first entry, "What I've done" lets everybody in the team know the current status of a project
- The second entry, "What I'm planning to do" lets everybody know what is being worked on, so there is no work clashes
- The third entry, "What's blocking me" allows the entire team to know what is blocking someone, so someone who knows about the issue can help solve it
- There seems to be a problem with `ami3` dictionary search. More testing required! @Anuv @Ankit 

### `pygetpapers`
- **EuPMC seems to have restructured the format of XMLs which has broken some parts of pygetpapers. @Peter, @Ayush currently working on it.**
- Complete modularization of APIs in `pygetpapers` using **APIPuggler** class
- Now its possible for third party to add new APIs without changing the main piece of code, by simply configuring it in `config.ini`

### TDD
- Demonstration of TDD workflow by PMR to test code, dictionaries and corpus 
- To make changes to a repository, create a `branch` and make edits in there, so as to not break code from the main branch.

### Crops dictionary review
- Review of progress of creation of dictionary by each KARYA intern 

### `docanalysis`
- @Shweata and @Ankt discussed together some issues with running `demo.py`

### Welcoming of NIPGR interns
- Project discussion for each of the NIPGR interns with @PMR and @Gita

## 20211007
**Biweekly Meeting: Thursday (0900 BST = 0800 UTC = 1330 IST)**

#### Attendees
- PMR
- Sagar
- Ayush
- Shweata
- Ankit (NIPGR)
- Anuv (NIPGR)
- Utkarsha (NIPGR)
- Anam (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Rageshwari (KARYA)

#### Minutes of meeting
* KARYA-enzyme wikidata id collection, scoping for additional crops, creating gene id diction, Cleaning dictionaries
* NIPGR Interns- 
* Utkarsha- Searching project
* Ankit-Natural Language processing techniques on current papers, Find commonest words: use NLTK English lang stopwords
* Pyami xml dictionary creation and testing

***

## 20211011
**Biweekly Meeting: Monday (0900 BST = 0800 UTC = 1330 IST)**

@GY will not be present

#### Agenda:
- management
  - attendance problems
  - standups and any general problems
- TDD dictionary checker. @Peter Murray-Rust to demo. I have used unit tests to write a dictionary creator/validator pyami/AMIDict . It is NOT complete. This session may include some simple coding.
  - Test-Driven-Development overview and relevance for:
     - code
     - dictionary creating/editing
     - dictionary validation
     - corpus validation
- TPS dictionaries @Sagar Jadhav to review
  - @Anam Anjum
  - @Anjali Shekhawat
  - @Prachi Singh
  - @Rageshwari Singh
- non-plant dictionaries @Sagar Jadhav to review
  - enzyme names
  - plant prefixes
- pygetpapers @Ayush Garg overview of plugins and issues (not coding details). Preparation for JOSS (I spoke to a reviewer yesterday at dinner).
- docanalysis@Shweata Hegde @Ankit Lade
  - generation of terms.
- Outreach Asia-Pacific talk by @Peter Murray-Rust. I will highlight this project! I may want video clips

#### Attendees
- PMR
- Sagar
- Ayush
- Shweata
- Anuv (NIPGR)
- Ankit (NIPGR)
- Utkarsha (NIPGR)
- Anam (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Rageshwari (KARYA)

### `pygetpapers`
- PMR and Ayush discussed about the problems with EUPMC query responses. 
- JOSS manuscripts updates

### TDD
- PMR continued TDD for  testing dictionary

### Dictionaries 
- Testing of dictionaries created by KARYA interns using the tests developed by PMR

### Update
- NIPGR interns shared their project updates

### `ami3`
- Patch applied that was causing the software to crash when creating a datatable

***

## 20211018
**Biweekly Meeting: Monday (0900 BST = 0800 UTC = 1330 IST)**

#### Agenda:
- management
  - attendance problems
  - standups and any general problems
  - KARYA reporting
- TDD dictionary tool pyamidict. @Peter Murray-Rust to demo. This can now add wikidataIDs and descriptions.
  - Test-Driven-Development overview and relevance for:
    - code
    - dictionary creating/editing
    - dictionary validation
    - corpus validation
- TPS dictionaries @Sagar Jadhav to review. Also maybe add Wikidata
  - @Anam Anjum
  - @Anjali Shekhawat
  - @Prachi Singh
  - @Rageshwari Singh
- non-plant dictionaries @Sagar Jadhav to review ; also Wikidata?
  - enzyme names
  - plant prefixes
- pygetpapers @Ayush Garg 
- docanalysis@Shweata Hegde @Ankit Lade
  - generation of terms.
  - TODO write list of terms to file, edit,  preserve metadata and read into pyami to create dict. Pyami is well positioned to accept
- *** Outreach Asia-Pacific talk by @Peter Murray-Rust. I will highlight this project! I may want video clips
- Outreach Climate Hackathon. @Simon Worthington and I are preparing this at FORCE-11 and will use our current toolset (pygetpapers, docanalysis, pyamidict, pyamisearch)
- @Anuv report on images. @Anuv and I made great progress on Friday. @Peter Murray-Rust progress on images
- @Ankit Lade report on NLP. Will need session?
- @Utkarsha Pande @Sagar Jadhav terpene projects. Integration of dictionaries
- WikidataCon

#### Attendees
- PMR
- Gita
- Sagar
- Ayush
- Shweata
- Anuv (NIPGR)
- Ankit (NIPGR)
- Utkarsha (NIPGR)
- Anam (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Rageshwari (KARYA)

### Outreach
- WikidataCon
  - Decided the format and proposal for WikidataCon presentation. 
  - Mini-presentations by @Anam, @Anjali, @Prachi, @Rageshwari on their dictionary. 
- Presentation in China
  - Presentation by @Ayush on `pygetpapers`
  - Presentation by @Shweata on `docanalysis` 
- Presentation planning added to #outreach on Slack

### Crop Dictionaries
- Review of the crop tps dictionary for each Karya intern
- Solving issues related to tps dictionaries 

### NIPGR projects
- @Utkarsha to work on her project with @Sagar
- @Ankit put forward project proposal

### `pyamniimage`
- Update on past week's development by @PMR and @Anuv

***

## 20211021
**Biweekly Meeting: Thursday (0900 BST = 0800 UTC = 1330 IST)**

> "Plants are sometimes better chemists than humans!" -PMR

#### Agenda:
- management
  - attendance problems
  - standups and any general problems
  - KARYA reporting
- WikidataCon:
  - @Shweata Hegde has submitted a proposal and it's being reviewed. I am optimistic we'll get accepted (but I always am optimistic!). We need to create a clear simple narrative for the "why", "what", "How", of our work with each intern producing a clip taking a different aspect , in about 3 minutes , connected by @Shweata Hegde presentation
- We should do these clips anyway even if we don't get on the programme.
- TDD dictionary tool pyamidict. @Peter Murray-Rust to demo. This can now add wikidataIDs and descriptions.
  - ACTION. All interns use pyamidict to validate their dictionaries and add Wikidata
  - add EC numbers
- TPS dictionaries @Sagar Jadhav to review. Also maybe add Wikidata
  - @Anam Anjum
  - @Anjali Shekhawat
  - @Prachi Singh
  - @Rageshwari Singh
- non-plant dictionaries @Sagar Jadhav to review ; also Wikidata?
  - enzyme names
  - plant prefixes
- pygetpapers @Ayush Garg 
- docanalysis@Shweata Hegde @Ankit Lade
  - generation of terms.
  - TODO write list of terms to file, edit,  preserve metadata and read into pyami to create dict. Pyami is well positioned to accept
  - @Ankit Lade to collate corpora flattened to text files that will be used for extracting terms and practising annotation
- *** Outreach Asia-Pacific talk by @Peter Murray-Rust. I will highlight this project! I may want video clips . Will need clips from @Ayush Garg @Shweata Hegde @Anuv
- Outreach Climate Hackathon. @Simon Worthington and I are preparing this at FORCE-11 and will use our current toolset (pygetpapers, docanalysis, pyamidict, pyamisearch)
- Outreach Wikidata.
- @Anuv report on images. @Anuv and I made great progress on Friday. @Peter Murray-Rust progress on images. Ongoing.
- @Ankit Lade report on NLP. Will need session?
- @Utkarsha Pande @Sagar Jadhav terpene projects. Integration of dictionaries

#### Attendees
- PMR
- Sagar
- Shweata
- Anuv (NIPGR)
- Ankit (NIPGR)
- Utkarsha (NIPGR)
- Anam (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Rageshwari (KARYA)

### Outreach
- WikidataCon
  - Review of Shweata's slides for WikidataCon
  - Assignment of talk sections to @Anam, @Anjali, @Prachi, @Rageshwari
  - Dry run next week - guidelines in #outreach in Slack

### `py4ami`
- Discovered a workaround for the [py4ami installation issue](https://github.com/petermr/crops/issues/4).

### Dictionaries
- Reviewing intern tps dictionaries, spotting and fixing issues

### `pyamiimages`
- @Anuv presented the updates on analysing biosynthetic images
- @PMR talked about refactoring graph_lib
- @PMR demonstrated how SVG works

***

## 20211025
**Biweekly Meeting: Monday (0900 BST = 0800 UTC = 1330 IST)**

#### Attendees
- PMR
- Sagar
- Shweata
- Anuv (NIPGR)
- Ankit (NIPGR)
- Utkarsha (NIPGR)
- Anam (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Rageshwari (KARYA)

### Outreach
- WikidataCon
  - Dry run of the talk
  - Review of slides of @Shweata, @Anam, @Anjali, @Prachi and @Rageshwari

### `pyamiimage`
- @PMR updated his developments over the weekend

### Dictionary
- Review of current status of dictionaries

### Analysing Captions
- @PMR discussed with @Ankit about captions

***

## 20211028
**Biweekly Meeting: Thursday (0900 BST = 0800 UTC = 1330 IST)**

#### Attendees
- PMR
- Gita
- Sagar
- Shweata
- Anuv (NIPGR)
- Ankit (NIPGR)
- Utkarsha (NIPGR)
- Anam (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Rageshwari (KARYA)

### Progress review
- Ankit, Utkarsha and Anuv gave a presentation on the progress of their projects to PMR and Gita

### Outreach
- WikidataCon
  - PMR presented WikidataCon sides to Gita
  - Revisiting older slides for ideas
  - Dry run of the presentation by the team

### `pyamiimage`
- PMR discussed the updates to `pyamiimage`

***

## 20211101
**Biweekly Meeting: Monday (0900 BST = 0800 UTC = 1330 IST)**

#### Attendees
- PMR
- Sagar
- Shweata
- Anuv (NIPGR)
- Ankit (NIPGR)
- Utkarsha (NIPGR)
- Anam (KARYA)
- Anjali (KARYA)
- Prachi (KARYA)
- Rageshwari (KARYA)

### Outreach
- Debrief on WikidataCon
- Planning for the Ontologies and Asia-Pacific meet

### `pyamiimage`
- PMR and Anuv discussed progress on `pyamiimage`
   
## 20211108
**Biweekly Meeting: Monday (0900 BST = 0800 UTC = 1330 IST)**

#### Attendees
- PMR
- Sagar
- Shweata
- Ayush
- Anuv (NIPGR)
- Anjali 

### Outreach
- Debrief on InCoB 2021

### Goodbye to interns
- Reflection on the experience of KARYA interns
- How can we improve on the internship program 

### Futures
- Run pyamiimage on the images on paper
   
