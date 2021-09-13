INSTALLATIONS:
pygetpapers, ami, maven, jdk

WORK DONE TILL NOW:
Helped Prachi install metadata_analysis onto her device. 
Noticed that Prachi's laptop has little space left on it, and therefore, going ahead with anaconda's installation would not be ideal for her. Hence, I installed VSCode on to her laptop and we were able to run metadata_analysis.py. Installed bs4 and scispacy based on the requirements.txt individually. 

PROJECT IDEA:
Problem Statement:
The research papers that are returned by pygetpapers by querying the Europe PMC database may not be relevant to what the user is trying to find. Hence, it is necessary to assign a relevance score so that the user does not have to go through all the research papers queried. 

Steps:
1) Specify a query in pygetpapers and download 5 research papers.
2) Mine relevant phrases/keywords from the abstract/introduction by taking a small dataset for those 10 papers downloaded.
3) Create a dictionary of keywords from these 5 pages, assign priorities to the each word based on the frequency and location of occurance.
4) Now query a large number of research papers, and apply the dictionary model made in the previous step to these research papers and assign a relevance score to each of the pdf research papers.
5) Reject the irrelevant research paper pdfs which have a threshold score below the specified value.


RESEARCH PAPERS:
Sagar provided me with a research paper titled "autoBioSeqpy: A Deep Learning Tool for the Classification of Biological Sequences," which I went through. AutoBioSeqpy is a tool to classify deep learning sequences and it is available on GitHub.
To use it, the process is described below:
1) Pip install the requirements and the dependencies
2) Navigate to the directory and run 
           python running.py --help
3) Specify parameters using the paraparser module.
4) Biological sequences get encoded into model readable sequences using the dataProcess module.
5) Import the module moduleRead to load and initialize the module. 




