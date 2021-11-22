### INTRODUCTION
Terpene synthases(TPS) are the primary  enzymes in the formation of low molecular weight terpene metabolites. The organization of terpene synthase in large gene families contribute to time variable formation of a diverse group of terpene metabolites. Identifying terpene synthases and their effects; may help plant geneticists and breeders develop chemotypes with desired terpene profiles. The structural diversity and complexity of terpenes generates an enormous potential for mediating plant-environment interactions. 
### SYSTEM SPECIFICATIONS
## Processor – AMD A4 3330MX APU With Radeon™ HD graphics (2CPUs),~2.2GHz
## Installed RAM – 2048mb
## System type - 32-bit operating system, x86-based processor
## Windows 7 ultimate (6.1, Build 7601)
## Version CCB.03.61.31F.6B
### INSTALLATIONS
Installed python3.8 and apache-maven 3.8.2 – 06/09/2021
Faced problem installing ami3 due to installation of wrong java version,
Successfully installed ami3 with the help of Anuv- 19/09/2021
### PYGETPAPERS
1.	Downloaded pygetpapers by running this command `-q "terpene synthase volatile mentha AND (((SRC:MED OR SRC:PMC OR SRC:AGR OR SRC:CBA) NOT (PUB_TYPE:"Review")))" -o menthaTPS -x -p` -06/09/2021
2.	Collecting volatiles of Terpene synthases, TPS etc. of Mentha from the pygetpapers. -06/09/2021
3.	Downloaded supplementary pygetpapers by run this command `-q "terpene synthase volatile mentha AND (((SRC:MED OR SRC:PMC OR SRC:AGR OR SRC:CBA) NOT (PUB_TYPE:"Review")))" -o menthaTPS -x -p -s `-06/09/21
4.	Done with a .xml sheet and save the file in .txt format. -11/09/21 TPS
### CREATING DICTIONARY
1.	I collected 234 TPS removing duplicates. -11/09/21
•	I used following commands to create a dictionary
`amidict -v --dictionary eo_Gene --directory gene --input gene.txt create --informat list --outformats xml`
•	Create corpus using this command `pygetpapers -q "terpene synthase TPS plant volatile" -o TPSvolatile -x -p -k 27`
2.	Creating dictionary [eo_menthaTPS](https://github.com/petermr/crops/blob/abb615ec8464dbf773a694541c09f5cee8882d18/Mentha/eo_menthaTPS.xml)(https://github.com/petermr/crops/blob/main/Mentha/eo_Gene.xml) 10/09/21
### TESTING DICTIONARY
3.	Then did the sections by running this command `ami -p "TPSvolatile"` section and by this sectioning is done. - 19/09/21
4.	By running this command `ami -p "TPSvolatile" search --dictionary eo_Gene.xml`
•	Came across this error `java.lang.NullPointerException`
TO overcome this error I followed the following commands in command prompt
1. `cd ami3`
2. `git pull`
3. `mvn clean install -Dmaven.test.skip=true`
Now run the dictionary testing command `ami -p "TPSvolatile" search --dictionary eo_Gene.xml`
one can edit the name as per their corpus and dictionary.
* Successfully tested the dictionary without error
![screenshot](https://github.com/petermr/crops/blob/0cfeb38fecc1b423269589f61c6bbdf8bc387c8e/assets/dicttest.PNG)

## FULL DATA TABLE FOR MENTHA TPS
![FULL Data table](https://github.com/petermr/crops/blob/9c34f8ce58ee7e9ed724ec2fb3552a0df78da49f/assets/full%20data%20table.PNG)
Not getting the fourth column with term count in my full data table.
* resolved this issue by changing the path of the dictionary which was earlier in some other folder named 'gene' then brought it back to the folder where mentha TPS volatile corpus was present that was named 'as'.
* then again given the command `ami -p "menthaTPS" search --dictionary eo_menthaTPS.xml`, and successfully got the full data table which is as follows with four columns.
![full data table](https://github.com/petermr/crops/blob/9d7e319b5ac80f6142d6aa51e84eb2b87be139de/assets/full%20data%20table%20correct.PNG)
## TESTING PYAMI DICTIONARY
opted following steps for this 
1. First of all run this command `pip install py4ami` in visual code editor
*I got an error while doing this that is as follows 
![pyami](https://github.com/petermr/crops/blob/4c31aa9f0e1f64da24b346a578b0475e37e85749/assets/sspy.PNG)
After this I thought this is happening because of lower version of python so I ran the command in yellow that is `c:\program files\python38-32\python.exe-m pip install --upgrade pip`
Again I Got error that is ![pyami2](https://github.com/petermr/crops/blob/4c31aa9f0e1f64da24b346a578b0475e37e85749/assets/c2.PNG)
## CITRUS TPS 
Downloaded pygetpapers for citrus using the same command as of mentha, just edit the mentha with citrus.

Collected volatiles of terpene synthases or TPS, made XML file with columns of Genus, Species, Gene IDs, TPS names, functional annotation and tps classification. 
### Scilitanalysis
scilitanalysis will automate the process of term extraction from papers 
# PROCEDURE EMPLOYED FOR DOWNLOADING 
* First download a code editor for building and debugging modern web and cloud applications. I went for VISUAL CODE EDITOR.
* After successfully installing code editor install python, leave it if already installed and check if its already present by following steps 
open VS code create a new terminal( Ctrl+ shift+ ') and run the command `python --version`
* After that download excel viewer from VS code 
# Scilitanalysis installations 
 * First of all git clone the repository to your PC by following steps- Go to the link [https://github.com/ShweataNHegde/scilitanalysis.git](https://github.com/ShweataNHegde/scilitanalysis.git) open code and copy the link present there and run the command  command  `git clone <url>`in command prompt. Like this the repository will be cloned in your PC. 
* After that install all the dependencies by running these commands in new terminal of VS code
 
             `pip install yake`

             `pip install bs4`

             `pip install scispacy`


 while installing scispacy I came across an ERROR i.e.

`ERROR: Could not find a version that satisfies the requirement thinc==8.0.3 (from versions: 1.0, 1.1, 1.2, 1.3, 1.4, 1.5, 1.41, 1.42, 1.60, 1.61, 1.62, 1.63, 1.64, 1.65, 1.66, 1.67, 1.68, 1.69, 1.70, 1.71, 1.72, 1.73, 1.74, 1.75, 1.76, 2.0, 3.0, 3.1, 3.2, 3.3, 3.4.1, 4.0.0, 4.1.0, 4.2.0, 5.0.0, 5.0.1, 5.0.2, 5.0.3, 5.0.4, 5.0.5, 5.0.6, 5.0.7, 5.0.8, 6.0.0, 6.1.0, 6.1.1, 6.1.2, 6.1.3, 6.2.0, 6.3.0, 6.4.0, 6.5.0, 6.5.2, 6.6.0, 6.7.0, 6.7.1, 6.7.2, 6.7.3, 6.8.0, 6.8.1, 6.8.2, 6.9.0, 6.10.0, 6.10.1.dev0, 6.10.1, 6.10.2.dev0, 6.10.2.dev1, 6.10.2, 6.10.3.dev0, 6.10.3.dev1, 6.10.3, 6.10.4.dev0, 6.11.0.dev2, 6.11.1.dev0, 6.11.1.dev1, 6.11.1.dev2, 6.11.1.dev3,`
`6.11.1.dev4, 6.11.1.dev6, 6.11.1.dev7, 6.11.1.dev10, 6.11.1.dev11, 6.11.1.dev12, 6.11.1.dev13, 6.11.1.dev15, 6.11.1.dev16, 6.11.1.dev17, 6.11.1.dev18, 6.11.1.dev19,`
`6.11.1.dev20, 6.11.1, 6.11.2.dev0, 6.11.2, 6.11.3.dev1, 6.11.3.dev2, 6.12.0, 6.12.1, 7.0.0.dev0, 7.0.0.dev1, 7.0.0.dev2, 7.0.0.dev3, 7.0.0.dev4, 7.0.0.dev5, 7.0.0.dev6, 7.0.0.dev8, 7.0.0, 7.0.1.dev0, 7.0.1.dev1, 7.0.1.dev2, 7.0.1, 7.0.2, 7.0.3, 7.0.4.dev0, 7.0.4, 7.0.5.dev0, 7.0.5, 7.0.6, 7.0.7, 7.0.8, 7.1.0.dev0, 7.1.0, 7.1.1,`
`7.2.0.dev3, 7.2.0, 7.3.0.dev0, 7.3.0, 7.3.1, 7.4.0.dev0, 7.4.0.dev1, 7.4.0.dev2, 7.4.0, 7.4.1, 7.4.2, 7.4.3, 7.4.4, 7.4.5, 8.0.0.dev0, 8.0.0.dev2, 8.0.0.dev4, 8.0.0a0, 8.0.0a1, 8.0.0a2, 8.0.0a3, 8.0.0a6, 8.0.0a8, 8.0.0a9, 8.0.0a11, 8.0.0a12, 8.0.0a13, 8.0.0a14, 8.0.0a16, 8.0.0a17, 8.0.0a18, 8.0.0a19, 8.0.0a20, 8.0.0a21, 8.0.0a22, 8.0.0a23, 8.0.0a24, 8.0.0a25, 8.0.0a26, 8.0.0a27, 8.0.0a28, 8.0.0a29, 8.0.0a30, 8.0.0a31, 8.0.0a32, 8.0.0a33, 8.0.0a34, 8.0.0a35, 8.0.0a36, 8.0.0a40, 8.0.0a41, 8.0.0a42, 8.0.0a43, 8.0.0a44, 8.0.0rc0, 8.0.0rc1, 8.0.0rc2, 8.0.0rc3, 8.0.0rc4, 8.0.0rc5, 8.0.0rc6.dev0, 8.0.0rc6, 8.0.0, 8.0.1, 8.0.2, 8.0.3, 8.0.4, 8.0.5, 8.0.6, 8.0.7, 8.0.8, 8.0.9, 8.0.10)`
`ERROR: No matching distribution found for thinc==8.0.3`
The same error occurred even after running `pip install thinc=8.0.3`