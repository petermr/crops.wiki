##  *SYSTEM SPECIFICATIONS*

### •_Processor_ – AMD Athlon(tm) X2 Dual-Core QL-64  2.10 GHz

### •_Installed RAM_ – 4.00 GB

### •_System type_ - 64-bit operating system

•Windows 7 Home Single Language


## **INSTALLATIONS**

•Installed system compatible versions of python3 (I had 3.6.0), git (I had "2.33.0.windows.2"), java (I had "1.8.0_301") and maven from the following page (it contains all the detailed instructions and necessary links for above mentioned installations) -
          [Documentation of Getpapers and ami](https://github.com/petermr/openVirus/wiki/Documentation-of-getpapers-&-ami)– (01/09/2021)

•Path setting and installation of ami3 – (02/09/2021)

•Faced some issues in installation of pygetpapers by using the command –
           
           `pip install pygetpapers` 
           
            There was an error repeatedly showing -

            `pip is not recognized as an internal or external command`

•Installed pygetpapers by using this instead (as my system was facing some issues in installing pip)– 
           
           `python –m pip install pygetpapers` 

 – (03/09/2021)


## **SCOPING OF LITERATURE AFTER DOWNLOADING FROM PYGETPAPERS**
Instructions in detail onto this page - [crop5 - petermr](https://github.com/petermr/CEVOpen/wiki/crop5)

### 1.Downloaded papers by running this command –
          `
           -q "terpene synthase volatile Vitis vinifera AND (((SRC:MED OR SRC:PMC OR SRC:AGR OR SRC:CBA) NOT (PUB_TYPE:"Review")))" -o VitisTPS -x -p`

 (-05/09/2021)

2.Collected volatiles of Terpene synthases, TPS etc. of Vitis vinifera from papers. (-06/07/21)

### 3.Downloaded supplementary papers by running this command (folder name is changed here, it’s ViTPS instead of VitisTPS after facing issues due to similar named folder’s presence)–

           `-q "terpene synthase volatile Vitis vinifera AND (((SRC:MED OR SRC:PMC OR SRC:AGR OR SRC:CBA) NOT (PUB_TYPE:"Review")))" -o ViTPS -x -p -s`

 (-06/09/21)

4.Completed and refined the [.xml sheet](https://github.com/petermr/crops/blob/main/Vitis%20vinifera/Vitis%20TPS.xlsx) and saved it in .txt format. (- 12/09/21)  


## *DICTIONARY CREATION*
Exemplified on this page - [crop5 - petermr](https://github.com/petermr/CEVOpen/wiki/crop5)

1.Collected 680 TPS removed duplicates. (- 14/09/21)
### •Used following commands to create a dictionary –
           
           `amidict -v --dictionary eo_Gene --directory gene --input gene.txt create --informat list --outformats xml`

### •Created corpus using command –
           
           `pygetpapers -q "terpene synthase TPS plant volatile" -o TPSvolatile -x -p -k <number of papers>`

## 2.Created [eo_VVinifera](https://github.com/petermr/crops/blob/main/Vitis%20vinifera/eo_VVinifera.xml) – (15/09/21)

## 3.Now did sections by running the command –
           
           `ami -p "TPSvolatile" section `

 (- 15/09/21)


## **TESTING DICTIONARY**

## 4.Tested the dictionary using command -
           
           `ami -p "TPSvolatile" search --dictionary eo_Gene.xml` (- 15/09/21)


## **WIKI PAGE CREATION **– (16/09/2021)
## Started work on installing related softwares for metadata analysis script with Utkarsha Pande.
   - Installed visual studio. Added extensions - python, prettiercode, excel to csv. -(17-09-2021) 
   - `python -m pip install yake`
   - `python -m pip install bs4`
   - `python -m pip install pandas`
   - `python -m pip install scispacy` -(18-09-2021)
   - `python -m pip install https://s3-us-west-2.amazonaws.com/ai2-s2-scispacy/releases/v0.4.0/en_ner_bionlp13cg_md-0.4.0.tar.gz` -(24-09-2021)
### Problems faced -
    Python version 3.6.0 which created ImportError name Deque -(19-09-2021)
    - `python -m pip install websockets` - to solve the import error problem but it did not work. 
    Python version upgraded to 3.6.7 -(24-09-2021)

## Generated the [csv file](https://github.com/petermr/crops/blob/main/Vitis%20vinifera/vitis_result_metadata_script.csv) for result section on Vitis vinifera. -(24-09-2021)

## Uploaded the dictionary files and the csv files in crop repository and updated the wiki page. -(25-09-2021)

## Dictionary editing and reupload on crops repository - (06-10-2021)
   [eo_VVinifera](https://github.com/petermr/crops/blob/main/Vitis%20vinifera/eo_VVinifera.xml)

### Testing the dictionary - `ami -p "TPSvolatile" search --dictionary eo_Gene.xml`
   Error occured - `java.lang.NullPointerException`
   Go to: `cd ami3`
   Copy latest changes: `git pull`
   rebuild the ami3: `mvn clean install -Dmaven.test.skip=true`

Now re run the command - `ami -p "TPSvolatile" search --dictionary eo_Gene.xml`

### Successfully tested the dictionary. - (07-10-2021)

### Obtained full data table but unable to get term count. - (08-10-2021)
    [full.dataTables.html](file:///E:/TPSvolatile/TPSvolatile/full.dataTables.html) 

### Obtained complete data table on my system after sorting the title mismatech error. - (23-10-2021)

    [full.dataTables.html](https://github.com/petermr/crops/blob/main/Vitis%20vinifera/full.dataTables.html)






 