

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
- Anuv
- Prathmesh
- Utkarsha 

### pygetpapers
Paper writing in progress.  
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