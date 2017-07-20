The "nmfCbica" folder contains scripts used to run NMF on CT data. Note that these scripts were copied from Cbica and would not run on Chead. 

### submit_script_extractBasesMT.sh
This is the main script to run NMF.

###  extractBasesMT
This is also necessary in the folder to run the above script.

### formatNmfData.m
This script takes the original NMF output Matlab file and formats it into a .csv file appropriate for R. 

### calcRecError.m
This script is used for calculating reconstruction error in the different NMF solutions. The remaining load_* scripts are called within the calcRecError script. 


