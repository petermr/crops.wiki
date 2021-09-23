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
1.	Downloaded pygetpapers by running this command <-q "terpene synthase volatile Zea mays AND (((SRC:MED OR SRC:PMC OR SRC:AGR OR SRC:CBA) NOT (PUB_TYPE:"Review")))" -o ZeaTPS -x -p> -06/09/2021
2.	Collecting volatiles of Terpene synthases, TPS etc. of Mentha from the pygetpapers. -06/09/2021
3.	Downloaded supplementary pygetpapers by run this command <-q "terpene synthase volatile mentha AND (((SRC:MED OR SRC:PMC OR SRC:AGR OR SRC:CBA) NOT (PUB_TYPE:"Review")))" -o menthaTPS -x -p -s> -06/09/21
4.	Done with a .xml sheet and save the file in .txt format. -11/09/21 TPS
### CREATING DICTIONARY
1.	I collected 234 TPS removing duplicates. -11/09/21
•	I used following commands to create a dictionary
<amidict -v --dictionary eo_Gene --directory gene --input gene.txt create --informat list --outformats xml>
•	Create corpus using this command <pygetpapers -q "terpene synthase TPS plant volatile" -o TPSvolatile -x -p -k 27>
2.	Creating dictionary [eo-gene](https://github.com/petermr/crops/blob/main/Mentha/eo_Gene.xml) 10/09/21
### TESTING DICTIONARY
3.	Then did the sections by running this command <ami -p "TPSvolatile"> section and by this sectioning is done. - 19/09/21
4.	By running this command <ami -p "TPSvolatile" search --dictionary eo_Gene.xml>
•	Successfully tested dictionary 
### Scilitanalysis
scilitanalysis will automate the process of term extraction from papers 
# PROCEDURE EMPLOYED FOR DOWNLOADING 


********