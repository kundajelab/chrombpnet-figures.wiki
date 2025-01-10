Reproducing Figures 6 and 7.

# Generating Figures

* Download TSV files from https://www.synapse.org/Synapse:syn64126763 (We will be releasing the CAGI TSV files ones we receive permissions from the original authors)
* Run notebooks in src/figures_factory/Fig6/ to generate the figures

# Generating TSV files 

## DsQTLs 
   
* Run the src/figures_factory/Fig6/preprocessing/format_dsqtls.ipynb with the following inputs.
  * Download Supplementary Table 1 from the deltaSVM study (Lee et al. 2015), available at https://staticcontent.springer.com/esm/art%3A10.1038%2Fng.3331/MediaObjects/41588_2015_BFng3331_MOESM26_ESM.xlsx 
  * Obtain the actual effect sizes from https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE31388 (file: GSE31388_dsQtlTable.txt.gz).
  * Obtain chrombpnet predictions using https://github.com/kundajelab/variant-scorer/ for the corresponding models
  * Obtain Enformer variant effect scores (TODO - provide scripts)

## European CaQTLs

* Run the src/figures_factory/Fig6/preprocessing/format_kumsaka_caqtls.ipynb with the following inputs.
  * Download summary stats and QTLs available at https://zenodo.org/records/13848268 (file: QTD100018.all.tsv.gz)
  * Obtain chrombpnet predictions using https://github.com/kundajelab/variant-scorer/ for the corresponding models
  * Obtain Enformer variant effect scores (TODO - provide scripts)

## African CaQTLs


##


 