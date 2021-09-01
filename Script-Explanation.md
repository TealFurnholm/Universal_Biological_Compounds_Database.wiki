## How the script works

### Get Input Files
There are lots of wgets - I put all that didn't contain a variable to the top in case the links need to be changed.


### Get Compounds
# multi mappings found here: https://pathbank.org/downloads/pathbank_all_metabolites.csv.zip
# technically more total unique mappings here: https://pubchem.ncbi.nlm.nih.gov/source/
pubchem-kegg-easy: 
https://pubchem.ncbi.nlm.nih.gov/#query=kegg&tab=substance
pubchem-chebi-easy;
https://pubchem.ncbi.nlm.nih.gov/#query=chebi&tab=substance
pubchem-biocyc-easy:
https://pubchem.ncbi.nlm.nih.gov/#query=biocyc&tab=substance
pubchem-hmdb-easy
https://pubchem.ncbi.nlm.nih.gov/#query=hmdb&tab=substance


inchi to chebi - https://ftp.ebi.ac.uk/pub/databases/chebi/Flat_file_tab_delimited/structures.csv.gz

hmdb to all the needed identifiers! https://hmdb.ca/system/downloads/current/hmdb_metabolites.zip
HMDB\d+|chemical_formula|average_molecular_weight|inchikey|kegg_id|chebi_id|biocyc_id|pubchem_compound_id|physiological_charge