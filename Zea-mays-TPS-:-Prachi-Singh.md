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

4. Done with a .xml sheet and save the file in .txt format. -07/09/21
[TPS](https://github.com/petermr/crops/blob/main/Zea%20mays/tps%20names%20of%20zea%20mays.xlsx%20%20%201111.txt%20save.txt)

# **********CREATING DICTIONARY**********

1. I collected 117 TPS removing duplicates. -08/09/21

- I used following commands to create an dictionary

2. Creating dictionary [eo- Zea gene ](https://github.com/petermr/crops/blob/main/Zea%20mays/eo_Gene.xml) 10/09/21

3. Firstly do the sections by running this command  `ami -p "TPSvolatile" section` and by this sectioning is done. - 13/09/21

4. Secondly by running this command ``ami -p "TPSvolatile" search --dictionary eo_Gene.xml ``

- I found an error `java.lang.NullPointerException` -13/09/21




## METADATA_ANALYSIS

1. 
2. 


