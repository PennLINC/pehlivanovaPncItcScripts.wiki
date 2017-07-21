The "itcScripts" folder contains scripts used to calculate k-values for analysis from the raw ITC data collected as part of the CNB.

## fitItcModel_062116.m
This script takes the raw ITC data (answers to 34 questions and reaction times for each question) and calculates k-values from the hyperbolic discounting model. 

The fitItcModel_062116.m script calls on the following two scripts: 
### importingItcData.m 
This script imports the raw ITC data from /subjectData/demoBehavData/n453_ITC_unique_bblids.csv into Matlab format. In the raw ITC data 1=chose immediate option, 2=chose delayed option.

### ITCScreenAnalysis_mp.m 
This script fits the hyperbolic discounting model. It loads a separate matlab file with the specific amounts and delays for all 34 questions in this task: /subjectData/itcRiskData/itemOrderITC.mat.In addition, the script calls on logisticGLMFitAug16.m to fit a multinomial logistic regression predicting subject responses from objective variables such as later amount, delay, and their interactions. In particular, we use the R2 from the multinomial logistic model  (mrnR2) as a QA measure of fit, and exclude subjects who have a R2 <.2 (this is done later when merging the k-values with other behavioral data.

The fitItcModel_062116.m script produces processed discounting data (k-values and other relevant variables) in the following file: /subjectData/itcRiskData/n453_Kvalues_08162016.csv, which is merged with the behavioral data in the sample assembly script.
