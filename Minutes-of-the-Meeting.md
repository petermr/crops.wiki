

## 20210921
**Software Meeting Tuesday  (0900BST == 1330 IST)** 

> "Everybody has something to contribute!" -PMR

### Agenda 
- pygetpapers manuscript
- docanalysis
  - examples of use
  - migration to CLI
  -migration away from Java ami3 to pyami
- pyami - latest developments
- development of cproject and ctree classes
  -output of globbing
  - file transformations
- imageanalysis (@Anuv)
  - reaction pathways for terpene biosynthesis
ALL WELCOME - this will be primarily code development but could be useful for people to watch and learn (edited) 
This is a voluntary meeting. You can join to watch and learn how programming workflow is managed internally. 

#### Attendees
- PMR
- Sagar
- Ayush
- Shweata
- Anuv
- Prathmesh
- Utkarsha 

### pygetpapers
**Current status: Paper writing in progress.**
For submitting paper to [JOSS](https://joss.theoj.org/) the following guidelines are to be met: [submitting guidelines](https://joss.readthedocs.io/en/latest/submitting.html)  
Expected criticism: 
- Software may appear to not be novel enough (needs detailed justification, @PMR)
- Third-party contribution appears to be hard (needs additional documentation: "How to add new repositories", @Ayush) 

General discussion of turning the functional code into clean excellent code:
- Each functions should be doing ONE thing.
- Exits should be handled gracefully.
- Hardcoded configuration of archives apis may break if the apis change
- Cleaning TODOs @Ayush

#### Resources
- [How to avoid elif or switch](https://www.youtube.com/watch?v=iCE1bDoit9Q&ab_channel=ArjanCodes)
- [Clean code - Bob Martin](https://gist.github.com/wojteklu/73c6914cc446146b8b533c0988cf8d29)
- [Generating cli man pages for python tools](https://stackoverflow.com/questions/7176560/generating-python-cli-man-page)

### docanalysis
**Current status: Alpha development**  
Unsupervised entity extraction from various sections of papers by looking for context using generic context-sensitive words. 
- General discussion on the working, usage and output of docanalysis.
- Decide what functionalities to include in the docanalysis CLI @Shweata.
#### Resources
- [Named Entity recognition](https://en.wikipedia.org/wiki/Named-entity_recognition) 

### pyami
**Current status: Alpha development**  
Tool for sectioning a fulltext CProject into its different sections. This is the python translation of the more developed ami3 written in Java.  
- General discussion on cleaning the code design and adding functionalities. 
- TODO: Debug a priority functionality @PMR
- Live debugging 

### imageanalysis
**Current status: Idea**
- TODO: Identify a corpus of 10 papers containing simple reaction pathway images for working on a proof of concept (@Sagar, @Anuv)
- Discussion on using caption analysis of images
- Discussion on using various image analysis tools for resolving chemical compounds, compound names and overlapped text and arrows
- Discussion on making a dictionary of labels found in an image
- General discussion on strategies of tackling different types of images

#### Resources
[Mining scientific images](https://www.slideshare.net/petermurrayrust/mining-scientific-images)  
[Mining scientific diagrams for facts](https://www.slideshare.net/petermurrayrust/mining-scientific-diagrams-for-facts)

