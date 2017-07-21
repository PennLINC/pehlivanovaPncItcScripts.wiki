The "itcScripts" folder contains scripts used to 
A separate matlab script takes the raw ITC data (answers to 34 questions and RT for each question) and calculates k-values from the hyperbolic discounting model: /pehlivanovaPncItcScripts/itcScripts/fitItcModel_062116.m. 

The fitItcModel_062116.m script calls on the following two scripts: 
/pehlivanovaPncItcScripts/itcScripts/importingItcData.m which imports the raw ITC data from /subjectData/demoBehavData/n453_ITC_unique_bblids.csv into Matlab format. In the raw ITC data 1=chose immediate option, 2=chose delayed option.
/pehlivanovaPncItcScripts/itcScripts/ITCScreenAnalysis_mp.m which fits the hyperbolic discounting model. This script uses a separate matlab file with the specific amounts and delays for this task: /subjectData/itcRiskData/itemOrderITC.mat.
In addition, the script calls on logisticGLMFitAug16.m to fit a multinomial logistic regression predicting subject responses from objective variables such as later amount, delay, and their interactions. In particular, we use the R2 from the multinomial logistic model  (mrnR2) as a QA measure of fit, and exclude subjects who have a R2 <.3.

The fitItcModel_062116.m script produces processed discounting data (k-values and other relevant variables) in the following file: /subjectData/itcRiskData/n453_Kvalues_08162016.csv, which is merged with the behavioral data above.

After running the ITC data through the delay discounting script, we discard 5 subjects who are not well fit by the hyperbolic discounting model, so effectively the sample is n=448.