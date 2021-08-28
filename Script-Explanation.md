## How the script works

### Get Input Files
There are lots of wgets - I put all that didn't contain a variable to the top in case the links need to be changed.


### Get Compounds
# multi mappings found here: https://pathbank.org/downloads/pathbank_all_metabolites.csv.zip
# technically more total unique mappings here: https://pubchem.ncbi.nlm.nih.gov/source/
pubchem-kegg-easy: 
https://pubchem.ncbi.nlm.nih.gov/pug2/pug2.cgi?format=json&query={%22Query%22:{%22Type%22:%22Download%22,%22Parameter%22:[{%22Name%22:%22DownloadType%22,%22String%22:[%22Summary%22]},{%22Name%22:%22RecordIDType%22,%22String%22:[%22SID%22]},{%22Name%22:%22CacheKey%22,%22String%22:[%22dTLSGFeFMjkFEzAKsnJ5JWGvYM9XvozC9ueXju32hY_t77k%22]},{%22Name%22:%22Format%22,%22String%22:[%22CSV%22]}]}}&filename=PubChem_substance_text_kegg_summary
pubchem-chebi-easy;
https://pubchem.ncbi.nlm.nih.gov/pug2/pug2.cgi?format=json&query={%22Query%22:{%22Type%22:%22Download%22,%22Parameter%22:[{%22Name%22:%22DownloadType%22,%22String%22:[%22Summary%22]},{%22Name%22:%22RecordIDType%22,%22String%22:[%22SID%22]},{%22Name%22:%22CacheKey%22,%22String%22:[%22J2CBWnojH58osZeoFdDeh8YM6WwMhC8zVRY0f04HJn5OHho%22]},{%22Name%22:%22Format%22,%22String%22:[%22CSV%22]}]}}&filename=PubChem_substance_text_chebi_summary
pubchem-biocyc-easy:
https://pubchem.ncbi.nlm.nih.gov/pug2/pug2.cgi?format=json&query={%22Query%22:{%22Type%22:%22Download%22,%22Parameter%22:[{%22Name%22:%22DownloadType%22,%22String%22:[%22Summary%22]},{%22Name%22:%22RecordIDType%22,%22String%22:[%22SID%22]},{%22Name%22:%22CacheKey%22,%22String%22:[%22qe4P1PtNnvGp3xbGlL5f6UdiIgKn_8dVvXDcGaZhzhimePI%22]},{%22Name%22:%22Format%22,%22String%22:[%22CSV%22]}]}}&filename=PubChem_substance_text_biocyc_summary
pubchem-hmdb-easy
https://pubchem.ncbi.nlm.nih.gov/pug2/pug2.cgi?format=json&query={%22Query%22:{%22Type%22:%22Download%22,%22Parameter%22:[{%22Name%22:%22DownloadType%22,%22String%22:[%22Summary%22]},{%22Name%22:%22RecordIDType%22,%22String%22:[%22SID%22]},{%22Name%22:%22CacheKey%22,%22String%22:[%2246RFnqHTxG_zQUxYziAFdx2DT-MSD1-HJaJEyz6zVso-qmo%22]},{%22Name%22:%22Format%22,%22String%22:[%22CSV%22]}]}}&filename=PubChem_substance_text_hmdb_summary