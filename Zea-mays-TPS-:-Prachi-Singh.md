## INTRODUCTION 

TPS (Terpene synthases) is an enzyme that causes synthesis or formation of more complex molecules. Terpene synthases are therefore the chemicals that catalyze the creation of certain terpenes. Identifying terpene synthases and their effects; may help plant geneticists and breeders develop chemotypes with desired terpene profiles. Terpenes synthases have a role in producing important molecules in metabolism, these molecules are part of a large group called terpenoids.

## SYSTEM SPECIFICATIONS
	
Processor	- Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz   1.80 GHz

Installed RAM	- 8.00 GB

System type	- 64-bit operating system, x64-based processor

Windows 10 Home Single Language

Version	20H2





## ********INSTALLATIONS********

Installed ami3, python3.9 and maven - 02/09/2021


## **PYGETPAPERS**

1. Download pygetpapers by run this command  `-q "terpene synthase volatile Zea mays AND (((SRC:MED OR SRC:PMC OR SRC:AGR OR SRC:CBA) NOT (PUB_TYPE:"Review")))" -o ZeaTPS -x -p  `
 -05/09/2021

2. Collecting volatiles of Terpene synthases, TPS etc. of Zea mays from the pygetpapers. -06/07/21

3. Download supplementary pygetpapers by run this command `-q "terpene synthase volatile Zea mays AND (((SRC:MED OR SRC:PMC OR SRC:AGR OR SRC:CBA) NOT (PUB_TYPE:"Review")))" -o ZeaTPS -x -p -s `
 -06/09/21

4. Done with a .xml sheet and save the file in .txt format [TPS NAMES.xml](https://github.com/petermr/crops/blob/main/Zea%20mays/tps%20names%20of%20zea%20mays.xlsx%20%20%201111.xlsx) -08/09/21


# **********CREATING DICTIONARY**********

1. I found 70 TPS after removing duplicates. 08/09/21

- While creating the dictionary we have to follow some rules like:

:- remove leading and trailing whitespace in attribute values:

<entry term=" abc " ...
should be edited to
<entry term="abc"

:- remove whitespace in some hyphenated values:
<entry term="beta- ocimene"
should be:
<entry term="beta-ocimene"




- I used following commands to create an dictionary

`amidict -v --dictionary eo_Gene --directory gene --input gene.txt create --informat list --outformats xml`



- Create corpus using this command ``pygetpapers -q "terpene synthase TPS plant volatile" -o TPSvolatile -x -p -k <number of papers>``

2. Created dictionary [eo-ZeaTPS ](https://github.com/petermr/crops/blob/main/Zea%20mays/eo_ZeaTPS.xml) 08/09/21

**TESTING DICTIONARY**

3. Now do the sections by running this command  `ami -p "TPSvolatile" section` and by this sectioning is done. - 13/09/21

4. By running this command ``ami -p "TPSvolatile" search --dictionary eo_Gene.xml ``

5. We get an error`` java.lang.NullPointerException``

![java error](https://github.com/petermr/crops/blob/main/assets/java%20error.png)

- So, we have to fix it with the latest version of ami3

6. To update your ami installation, follow these steps:

Navigate to your ami3 directory: `cd ami3`
- Copy latest changes: `git pull`
- rebuild the ami3: `mvn clean install -Dmaven.test.skip=true`

7. Now you run the testing command` ami -p "TPSvolatile" search --dictionary eo_Gene.xml`

(Change the name as per your dictionary and corpus)


8. Successfully tested the dictionary - 28/09/21

- As i shown below:-

![output of dictonary](https://github.com/petermr/crops/blob/main/assets/2.png)

9. eo_ZeaTPS dictionary

[full data table.html](https://github.com/petermr/crops/blob/main/Zea%20mays/full.dataTables.html)

- Full data table as shown below:-

![eo_ZeaTPS](https://github.com/petermr/crops/blob/main/assets/Screenshot%20(95).png)
![OTHER](https://github.com/petermr/crops/blob/main/assets/Screenshot%20(96).png)

****DIFFICULTIES****
- Not able to get term count for the dictionary terms but only for the word frequencies.

- So we have to go through with the steps as I given below:-

1. Check the title of your dictionary internally as per externally also.
2. Then change the path for your dictionary just put it in your corpus.
3. Then run the command `ami -p "TPSvolatile" search --dictionary eo_Gene.xml``
(Change the corpus name and dictionary name as per your dictionary name is given)

Here are the result of getting full data table as I shown below:-

![Full data table ](https://github.com/petermr/crops/blob/main/assets/zea%20tps%20full%20DT.PNG)

# For creating pyami dictionary 

**The pyamidict software will check up for these things but it’s a good idea to clean up this.**

1.remove any duplicate `<entry>'s`
`<entry term="beta-ocimene">`
`</entry>`

`<entry term="beta-ocimene">`
`</entry>`
 
should condense to:
`<entry term="beta-ocimene">`
`</entry> `


but make sure you don't lose other info like synonyms.


# Testing pyami dictionary 

1. You have to git clone [Pyami ](https://github.com/petermr/pyami) 

2. Pyami code for testing dictionaries 

(pyami/test/test_cevopen_tps_dictionaries.py.)

3. Run `cd /Users/ggs1/pyami/test` open the `test_pyamidict_tdd.py` code in any code editor (install vscode and open this .py file) and add .. at lines 14 and 15 before 'py4ami'. So the lines 14 and 15 should be :
``from ..py4ami.xml_lib import XmlLib``
``from ..py4ami.dict_lib import AMIDict, AMIDictError, Synonym, Entry``
Run `cd /Users/gggs1/pyami/test` `pytest test_pyamidict_tdd.py` in the test folder. Ran 58 tests passed.

4. Open the `pyami/test/test_cevopen_tps_dictionaries.py` code in any code editor and add .. at line 1 before 'py4ami'. So the line 1 should be :
``from ..py4ami.dict_lib import AMIDict``
5. Run ``pytest test_cevopen_tps_dictionaries.py`` in the test folder. Ran 4 test_dictionaries, 3 passed 1 failed.






## METADATA_ANALYSIS

**Maintained by Prachi Singh and Prathmesh Sharma**


Taking help from Prathmesh in installing metadata_analysis: We followed the steps provided in the documentation but they didn't seem to work out for us, so Sagar advised us to install anaconda and pycharm in my device. However, I had very less storage space on my device, it didn't make sense to install anaconda as it is a 10 GB installation. We needed something lighter as a package manager for 256 GB SSD. We decided to go ahead with VSCode as a package-manager-cum-text-editor.


The steps we took for installation were as follows:

1. Download the repository for metadata_analysis from github from [metadata analysis](https://github.com/petermr/crops/tree/main/metadata_analysis)

2. Navigate to ...\crops\metadata_analysis and open metadata_analysis.py using VSCode.

3. We tried to run it directly and as expected, it threw an error. So, we created a new python environment using the command:
              `python -m venv myenv1`

4. We activated this virtual environment using the command:
              `.\env\Scripts\activate`

5. This took us to the python virtual environment. We decided to install the dependencies directly from `requirements.txt`. Upon doing so and running the program, the program threw an error.

6. We thought that this might be due to scispacy error, so we commented the line out to check whether the rest of the program was running or not (python runs a sequential manner, and scispacy error was listed on the top, so we didn't know if bs4 was actually being installed). As it turned out, none of the dependencies were being installed, because the program threw an error that said that bs4 wasn't being installed.

7. As a result, within this environment, we manually installed bs4, yake, and scispacy (using pip install)[scispacy error](https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.4.0/en_ner_bionlp13cg_md-0.4.0.tar.gz)

8. Then we ran metadata_analysis again, and it began to run without throwing any errors.





