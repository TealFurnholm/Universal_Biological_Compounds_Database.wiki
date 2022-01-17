Welcome to the Universal_Biological_Functions_Database wiki!

# PROCESS
## 1. Get Function ID <-> Name Conversions 
Will be needed for later annotations and for various 'omics secondary analyses
 * Download script [here](https://github.com/TealFurnholm/Universal_Biological_Functions_Database/blob/main/Get_Function_Names.pl):
>     perl Get_Function_Names.pl

## 2. Download BioCyc - requires manual input!
 * Request license: https://bioinformatics.ai.sri.com/ptools/licensing/ptools-license-intermediate.shtml
   * From the distribution email: paste the **URL** of your biocyc distribution into the wget command below: 
   * ex: wget -O biocyc_web.txt --no-check-certificate https://bioinformatics.ai.sri.com/ecocyc/dist/flatfiles-123456789
 * Download script found [here](https://github.com/TealFurnholm/Universal_Biological_Functions_Database/blob/main/Get_BioCyc.pl)
   * The username and password comes in your distribution email, is NOT your biocyc login!!
   * run commands in shell:
```
wget -O biocyc_web.txt --no-check-certificate https://bioinformatics.ai.sri.com/ecocyc/dist/flatfiles-123456789/
grep -oP "http.*\.tar\.gz" biocyc_web.txt > biocyc_files.txt
perl Get_BioCyc.pl -pwd=password -usr=username -in=biocyc_files.txt
```

## 3. Create Compounds Database
 * Cross maps ids from Chebi, Kegg, Biocyc, Inchi, PubChem, and HMDB
 * Gets molecular mass, formula, and charge
 * Download script [here](https://github.com/TealFurnholm/Universal_Biological_Functions_Database/blob/main/Create_Compounds_Database.pl):
   * run commands in shell:
>     perl Create_Compounds_Database.pl
   * the wgets are all at the top, in case a link breaks
   * pubchem is tricky, go to [pubchem](https://pubchem.ncbi.nlm.nih.gov/), do searches kegg, biocyc, chebi, and hmdb, select "substances", hit download, select csv, then (in chrome) pause the downloads, go to chrome downloads page, right-click/copy link - that is what you need for the pubchem 'wget' commands

## 4. Create Reactions Database
 * Cross maps ids from Rhea, Kegg, and Biocyc
 * Gets rxn direction, reactants and products
 * Gets kegg gene/biocyc monomer/EC #/uniprot id to reaction conversions
 * Download script [here](https://github.com/TealFurnholm/Universal_Biological_Functions_Database/blob/main/Create_Reactions_Database.pl):
   * run commands in shell:
>     perl Create_Reactions_Database.pl
