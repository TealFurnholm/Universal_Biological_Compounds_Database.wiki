Welcome to the Universal_Biological_Functions_Database wiki!

# PROCESS
## 1. Get Function ID <-> Name Conversions 
Will be needed for later annotations and for various 'omics secondary analyses
 * Download script [here](https://github.com/TealFurnholm/Universal_Biological_Functions_Database/blob/main/Get_Function_Names.pl):
>     perl Get_Function_Names.pl

## 2. Download BioCyc - requires manual input!
 * Request license: https://bioinformatics.ai.sri.com/ptools/licensing/ptools-license-intermediate.shtml
   * From the distribution email: paste the URL of your biocyc distribution into the wget command below: 
   * ex: wget -O biocyc_web.txt http://bioinformatics.ai.sri.com/ecocyc/dist/flatfiles-52983746
 * Download script found [here](https://github.com/TealFurnholm/Universal_Biological_Functions_Database/blob/main/Get_BioCyc.pl)
   * The username and password comes in your distribution email, is NOT your biocyc login!!
   * run commands in shell:
>     wget -O biocyc_web.txt URL
>     grep -oP "http.*\.tar\.gz" biocyc_web.txt > biocyc_files.txt
>     perl Get_BioCyc.pl -pwd=password -usr=username -in=file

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


## OUTPUT FILES
### The Compound Database
==> all_compound_info_AUG_2021.txt <==
| compound id | formula | charge | mass | hmdb | inchi | biocyc | kegg | pubchem | chebi | name |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CHEBI:132297 | C10H16N | +1 | 150.241 |  | INCHI:MYWUZJCMWCOHBA-VIFPVBQESA-O | CPD-20960 |  | CID:40578311 | CHEBI:132297 | METHAMPHETAMINE;METHAMPHETAMINE_CATION |
| CID:40578311 | C10H16N | +1 | 150.241 |  | INCHI:MYWUZJCMWCOHBA-VIFPVBQESA-O | CPD-20960 |  | CID:40578311 | CHEBI:132297 | METHAMPHETAMINE;METHAMPHETAMINE_CATION |
| CPD-20960 | C10H16N | +1 | 150.241 |  | INCHI:MYWUZJCMWCOHBA-VIFPVBQESA-O | CPD-20960 |  | CID:40578311 | CHEBI:132297 | METHAMPHETAMINE;METHAMPHETAMINE_CATION |
| INCHI:MYWUZJCMWCOHBA-VIFPVBQESA-O | C10H16N | +1 | 150.241 |  | INCHI:MYWUZJCMWCOHBA-VIFPVBQESA-O | CPD-20960 |  | CID:40578311 | CHEBI:132297 | METHAMPHETAMINE;METHAMPHETAMINE_CATION |
| INCHI:ZYZCGGRZINLQBL-GWRQVWKTSA-N | C49H74N10O12 | 0 | 995.174 |  | INCHI:ZYZCGGRZINLQBL-GWRQVWKTSA-N |  | C05371 | CID:445434 | CHEBI:6925 | MICROCYSTIN_LR |
| C05371 | C49H74N10O12 | 0 | 995.174 |  | INCHI:ZYZCGGRZINLQBL-GWRQVWKTSA-N |  | C05371 | CID:445434 | CHEBI:6925 | MICROCYSTIN_LR |
| CHEBI:6925 | C49H74N10O12 | 0 | 995.174 |  | INCHI:ZYZCGGRZINLQBL-GWRQVWKTSA-N |  | C05371 | CID:445434 | CHEBI:6925 | MICROCYSTIN_LR |
| CID:445434 | C49H74N10O12 | 0 | 995.174 |  | INCHI:ZYZCGGRZINLQBL-GWRQVWKTSA-N |  | C05371 | CID:445434 | CHEBI:6925 | MICROCYSTIN_LR |
| 4-HYDROXY-BUTYRATE | C4H8O3 | 0 | 104.1045 | HMDB0000710;HMDB0015507 | INCHI:SJZRECIVHVDYJC-UHFFFAOYSA-M;INCHI:SJZRECIVHVDYJC-UHFFFAOYSA-N | 4-HYDROXY-BUTYRATE;CPD-8575 | C00989;C01991 | CID:10413;CID:3037032 | CHEBI:136596;CHEBI:16724;CHEBI:30830 | 4_HYDROXYBUTANOATE;4_HYDROXYBUTYRATE |
| C00989 | C4H8O3 | 0 | 104.1045 | HMDB0000710;HMDB0015507 | INCHI:SJZRECIVHVDYJC-UHFFFAOYSA-M;INCHI:SJZRECIVHVDYJC-UHFFFAOYSA-N | 4-HYDROXY-BUTYRATE;CPD-8575 | C00989;C01991 | CID:10413;CID:3037032 | CHEBI:136596;CHEBI:16724;CHEBI:30830 | 4_HYDROXYBUTANOATE;4_HYDROXYBUTYRATE |
| C01991 | C4H8O3 | 0 | 104.1045 | HMDB0000710;HMDB0015507 | INCHI:SJZRECIVHVDYJC-UHFFFAOYSA-M;INCHI:SJZRECIVHVDYJC-UHFFFAOYSA-N | 4-HYDROXY-BUTYRATE;CPD-8575 | C00989;C01991 | CID:10413;CID:3037032 | CHEBI:136596;CHEBI:16724;CHEBI:30830 | 4_HYDROXYBUTANOATE;4_HYDROXYBUTYRATE |
| CHEBI:136596 | C4H8O3 | 0 | 104.1045 | HMDB0000710;HMDB0015507 | INCHI:SJZRECIVHVDYJC-UHFFFAOYSA-M;INCHI:SJZRECIVHVDYJC-UHFFFAOYSA-N | 4-HYDROXY-BUTYRATE;CPD-8575 | C00989;C01991 | CID:10413;CID:3037032 | CHEBI:136596;CHEBI:16724;CHEBI:30830 | 4_HYDROXYBUTANOATE;4_HYDROXYBUTYRATE |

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