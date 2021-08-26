Welcome to the Universal_Biological_Functions_Database wiki!

## PRIMARY PROCESS
1. Download BioCyc - will require license user name and password
2. Get user options (update compounds, reactions, proteins or all 3)
3. Download needed data
4. Compile compounds from Chebi, Kegg, and Biocyc: cross db id mapping, mass, charge, and formula
5. Compile reactions from Rhea, Kegg, and Biocyc: cross db id mapping, rxn direction, reactants and products
6. Get UniProt protein ids, BioCyc monomers, Kegg Genes - > link UniProt info (kegg genes, uniprot ids, monomers) to the reactions

## RUN THE SCRIPTS:
### Biocyc Download Option 1 - divide and conquer
This way you can get download done in a day or less, but requires multiple shells/a few more lines of code:
1. Please paste the URL of your biocyc distribution webpage into the wget command below: 
    - ex: wget -O biocyc_web.txt http://bioinformatics.ai.sri.com/ecocyc/dist/flatfiles-52983746
    - Paste command into your shell:  
>  - `wget -O biocyc_web.txt URL`
>  - `grep -oP "http.*\.tar\.gz" biocyc_web.txt > biocyc_files.txt`

2. Split the file into the number of shells you want to run simultaneously, more = faster
> * Command below splits into 6 files (xaa, xab, ... xaf), change the 6 below to however many shells you want to run
> * `split -n l/6 biocyc_files.txt`

3. Run each split file (eg xaa) in its own shell using the following command example
> * `perl Get_BioCyc.pl -pwd=password -usr=username -in=xaa`
> > - script found here: https://github.com/TealFurnholm/Universal_Biological_Functions_Database/blob/main/Get_BioCyc.pl
> > - the username and password is NOT your biocyc login!! 
> > - It is a generic license access BioCyc sends you (check your email)

### Biocyc Download Option 2 - just run the main script
Even if you don't pre download (Option 1), you can just run this script. 
<br>Without pre download, it will take several days (3-4 ish) to finish.<p>
### No matter what - run this script!
> `perl Create_Functions_Database.pl`
* To start from scratch, add -ua flags 
    - ex: perl Create_Functions_Database.pl -ua
    - Warning !!! The -u option will delete any existing output files!
* To only update part of the database
    - -c flag updates compounds
    - -r flag updates reactions
    - -p flag updates proteins
    - -a flag updates all three

## Output files
### The Compound Database
==> all_compound_info_AUG_2021.txt <==
| compound id | charge | formula | mass | kegg | biocyc | chebi | name |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1-2-BETA-D-GLUCANS | 0 | (C6H10O5)NH2O |  | C02490 | 1-2-BETA-D-GLUCANS | CHEBI:27517 | BETA-D-GLUCANS;A 1,2-BETA-D-GLUCAN |
| 1-2-DIGLYCERIDES | 0 |  | 146.09810 |  | 1-2-DIGLYCERIDES | CHEBI:49172 | DIACYL-SN-GLYCEROLS;A 1,2-DIGLYCERIDE |
| 1-2DHFLUORENE | 0 | C13H10O2 | 198.218 | C07724 | 1-2DHFLUORENE | CHEBI:28565 | AROMATICS;1,2-DIHYDROXYFLUORENE |
| 1-3-7-TRIMETHYLXANTHINE | 0 | C8H10N4O2 | 194.19076 | C07481 | 1-3-7-TRIMETHYLXANTHINE | CHEBI:27732 | CAFFEINE |

### The Reaction Database
Reactions are organized left-to-right ("LTR"), reactants to products, though the reaction can be bi-directional ("both").<br>
==> all_reaction_info_AUG_2021.txt <==
| ID | dir | left_kegg | left_biocyc | left_rhea | right_kegg | right_biocyc | right_rhea | kegg_rxn | biocyc_rxn | rhea_rxn |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1-ACYLGLYCEROL-3-P-ACYLTRANSFER-RXN | LTR | C00173;C00681 | ACYL-ACP;ACYL-SN-GLYCEROL-3P | CHEBI:138651;CHEBI:16018;CHEBI:16975;CHEBI:57970;CHEBI:64479 | C00229;C00416 | ACP;L-PHOSPHATIDATE | CHEBI:138651;CHEBI:16337;CHEBI:18359;CHEBI:29089;CHEBI:57970;CHEBI:58608;CHEBI:64479;CHEBI:89527;CHEBI:89528;CHEBI:89530 | R09381 | 1-ACYLGLYCEROL-3-P-ACYLTRANSFER-RXN | 42297;42299 |
| 16741 | LTR | C00040;C02112 | ACYL-COA;CPD-409 | CHEBI:17389;CHEBI:17984;CHEBI:58342 | C00010;C00165;C00641 | 1-2-DIGLYCERIDES;CO-A;DIACYLGLYCERIDES;DIACYLGLYCEROL;P-COUMAROYL-COA | CHEBI:15346;CHEBI:17815;CHEBI:18035;CHEBI:49172;CHEBI:57287;CHEBI:58342 | R01368 | 2-ACYLGLYCEROL-O-ACYLTRANSFERASE-RXN | 16741;32950 |
| 35668 | LTR | C00001;C00422 | TRIACYLGLYCERIDES;WATER | CHEBI:15377;CHEBI:17855 | C00080;C02403 | 1-2-DIGLYCERIDES;PROTON | CHEBI:15378;CHEBI:24636;CHEBI:28868;CHEBI:49172 |   |   | 35667;35668;35670 |

### UniProt To RXN Mapping
==>  all_upid_rxns_AUG_2021.txt  <==
| UniProt Id | Rhea Rxn | BioCyc Rxn |
| --- | --- | --- |
| C6E1S8 | 13065 |   |
| A0A0K8PT69 |   | GLYOXIII-RXN |
| A0A1A5XCM7 |   | METHIONINE--TRNA-LIGASE-RXN |
| Q8DY77 | 23372 | UDP-NACMUR-ALA-LIG-RXN |

### Kegg Gene to Kegg Rxn
==> all_kegg_rxns_AUG_2021.txt <==
| Kegg Gene | Kegg Rxn |
| --- | --- |
| CPRV:CYPRO_1134 | R04710 |
| XCB:XC_4099     | R02241;R09381 |
| DHK:BO996_23265 | R00858 |
| MLV:CVS47_02923 | R03643;R02964;R03816 |

### EC to top Reactions
==> all_ec_rxns_AUG_2021.txt <==
| EC Id | Rhea/Biocyc/Kegg Rxn |
| --- | --- |
| 1.1.1.10 | R01904 |
| 1.1.1.10 | L-XYLULOSE-REDUCTASE-RXN |
| 1.1.1.10 | 17025 |
| 1.1.1.106 | PANTOATE-4-DEHYDROGENASE-RXN |
| 1.1.1.106 | R02471 |
| 1.1.1.106 | 23000 |
| 1.1.1.107 | R01707 |