## Step1: Get Inputs
1. **BIOCYC:** The full Biocyc tar is just too big and borky to want to download in one go. Instead run
> `perl Get_BioCyc.pl`
2. MANUAL DOWNLOAD! Pubchem downloads are junky unparsable .csvs. Instead download the following as .csv files.
> * pubchem-kegg-easy: https://pubchem.ncbi.nlm.nih.gov/#query=kegg&tab=substance
> * pubchem-chebi-easy: https://pubchem.ncbi.nlm.nih.gov/#query=chebi&tab=substance
> * pubchem-biocyc-easy: https://pubchem.ncbi.nlm.nih.gov/#query=biocyc&tab=substance
> * pubchem-hmdb-easy: https://pubchem.ncbi.nlm.nih.gov/#query=hmdb&tab=substance 
3. There are lots of 'wget url' and REST API calls inside the script - I put at the top in case the links need to be changed.

## Step2: Make Compound Database
If you want to start from scratch, remove all old output files:<br> `rm all*; rm kegg*;`<br>
After downloading any new Pubchem and Biocyc files, run:<br>
`perl CreateCompoundDatabase.pl`
### How it works
1. Download/wget and set current version (month and year)
2. Load PathBank - name, formula, inchi, kegg, chebi, hmdb
3. Load HMDB - inchi, chebi, kegg, pubchem, hmdb, biocyc, mass, formula, charge, name
4. Load 4 PubChem files - chebi, kegg, hmdb, biocyc
5. Load Chebi.owl - chebi, pubchem, biocyc, hmdb, kegg, inchi, mass, charge, formula
6. Load chebi names - names for chebi, kegg, pubchem, hmdb, biocyc, uniprot
7. Load Biocyc cpd.dat - biocyc, kegg, chebi, pubchem, hmdb, inchi, name
8. Load Biocyc .xml - name, formula, charge, kegg, chebi, inchi, pubchem, hmdb
9. Load/Get Kegg - names, mass, formula
10. Invert cpd-formula - get formula-mass and formula-charge counts
11. Get top formula mass and charges
12. Loop through compounds, 
    - get top alt cpd ids (based on count of databases with each id-id association)
    - get top name and top formula, invert id-formula (for next step)
    - delete and replace all hash data with cleaned/narrowed info
13. Loop through formulas
    - loop through each id with formula
    - for each id loop through all other ids with formula 
    - compare all alt ids for both comparing ids, if they share at least 3 alt ids, merge the two
    - if the alt ids changed, re-loop (there are a lot of partials/incomplete) and see if more match
    - print out merged id
14. Print remaining IDs w/o formulas


## Step3: Make Reactions Database
