Maintained by : Utkarsha Pande 

# Table of Contents
- [System specifications :](#system-specifications--)
- [Installations](#installations)
  * [`pygetpapers`](#-pygetpapers-)
    + [Installing `pygetpapers`](#installing--pygetpapers-)
    + [Usage of `pygetpapers`](#usage-of--pygetpapers-)
  * [`ami3`](#-ami3-)
    + [Installing `ami3`](#installing--ami3-)
- [Project Ideas](#project-ideas-)

Reference : <small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## System specifications : 
* MacBook Air (13-inch, 2017)
* Processor: 1.8 GHz Dual-Core Intel Core i5
* Software: macOS Big Sur version 11.0.1

Date : 08/09/2021
## `pygetpapers`
It is a  powerful tool packaged as a python package developed from `getpapers` that helps in downloading full-text scientific texts, using open access repositories such as API. The tool can be accessed through a command-line interface (terminal). 

To know more details on `pygetpapers`: https://github.com/petermr/pygetpapers

###  Installing `pygetpapers`
1. Make sure you have `pip` and python installed. 
2. After downloading python, go to terminal and and run the command `pip install pygetpapers`.
3. Check if your installation was successful by typing `pygetpapers --help`.
4. `pygetpapers --help` should open the `pygetpapers` help prompt on terminal. 

*  ###  Usage of `pygetpapers` 
Enter your query on terminal : `pygetpapers -q "terpene synthase volatile plant_name " -o plant_nameTPS -x -p -s`

## `ami3`
`ami3` is a toolkit to manage (scholarly) documents by dividing the document(research papers) into various sections like abstract, materials ad methods, results, ethical statements and  acknowledgements which can be further used for text search and classifications. `ami3` is written in Java, and is designed to be a declarative system, with commands and data modules.

To know more about `ami3` and its working: https://github.com/petermr/ami3

Date - 09/09/2021

### Installing `ami3`
1.  <b>Install Java</b>

*  Install the latest version of Java on your system from https://www.java.com/en/download/
*  Test if the installation was successful by typing `java -version` on command line.

2. <b> Install JDK </b>

* Install latest JDk on your system from https://www.oracle.com/java/technologies/javase-jdk16-downloads.html
* Check JDK version by typing `ls /Library/Java/JavaVirtualMachines` on terminal.

3. <b> Install git </b>

*  Install git for your system from https://git-scm.com/downloads
* Check if git is successfully installed by typing `git -version`

4. <b> Install Maven </b>

* Install maven for your system from https://maven.apache.org/download.cgi. I installed `apache-maven-3.8.2-bin.zip` from this link.
* Unzip the `apache-maven-3.8.2-bin.zip` file in the downloads folder using `unzip apache-maven-3.8.2-bin.zip`.
* Move the `apache-maven-3.8.2` folder to `/Applications` by : 
```
pwd
cd downloads/
mv apache-maven-3.8.2/Applications/
cd /Applications
ls
```
* Close the terminal and open it again and set the path for mvn installation.
* For setting path : 

-> Open bash profile by `open -e .bash_profile`(In my case I did it in home directory) this will open a text edit file.

-> If the bash profile is not present in the directory, create it using `touch .bash_profile` and then open the bash profile using the above command.

-> Press enter to go to new line and edit the text file by pasting this in the file : 
```
export M2_HOME=/Applications/apache-maven-3.8.2
export PATH=$PATH:$M2_HOME/bin
```
-> Save the file and close it.

-> Type this `source .bash_profile`on command line.

-> And install maven by `mvn -install`

You can also follow this youtube link for maven installation : https://youtu.be/j0OnSAP-KtU

* Check the maven installation by typing `mvn -version` on the command line, it should show `apache-maven-3.8.2`.

Date - 10/09/2021

5. <b> `ami3` </b>
* Close and open the terminal and git clone the `ami3` repository on the terminal
```
git clone https://github.com/petermr/ami3.git
```
* Drag and drop the `ami3` folder from the home directory to the `/Applications` directory.

* Set the path for ami3, ppen bash profile by `open -e .bash_profile` and add the following lines : 
```
export A2_HOME=/Applications/ami3/target/appassembler
export PATH=$PATH:$A2_HOME/bin
```
* Save and close the bash profile.

* On the terminal change directory : 
```
cd \Applications
cd ami3
```

* Paste the following command, it will take some time for installation. 
```
mvn install -Dmaven.test.skip=true
```
* Check `ami3` installation by typing `ami --help`. It should open the help message.

*  ###  Usage of `ami3` 
1. Go through each paper to manually scop for TPS related to a crop.
2. Collect gene (names) terms such as CsTPS, MonoTPS and so on. Put those terms into excel file as a list and save excel file as gene.txt file and save it in the same directory as the `ami3`.
3. Enter your query on terminal : `amidict -v --dictionary eo_Gene --directory gene --input gene.txt create --informat list --outformats xml`.
4. Generates a XML file with eo_gene dictionary.

Date- 13/09/2021
* Ran metadata analysis on Tomato corpus and generated csv file for 'result' and 'abstract' section.

Date- 17-09/2021 - 25/09/2021

Helped Ragheshwari with metadata analysis script for Vitis vinifera. 

Problems faced :
* ImportError cannot import name Deque - so tried solving it using `pip install websockets` but `Deque` is not available for python versions 3.6.0 and below.
* Updated python version to 3.6.7 in Ragheshwari's system.
* Re-ran metadata analysis script for Vitis and generated csv file with TPS names in 'result' secion.

Date - 26/09/2021

## Project Ideas - 
1. Identifying the most common/species-specific terpene synthase in each of the 5 crops and then predicting the terpene synthase activity using machine learning algorithms.
* identifying the most common TPS enzymes that are specific for each crop species.
* prediction of enzyme activity from its amino acid sequence using computational approaches.
* develop machine learning platforms for predicting the chemical structures produced by a specific class of plant metabolic enzymes, terpene synthases. 

2. Phylogenetic tree of terpene synthases and annotation using ontologies to find the functional diversity among terpene synthases.