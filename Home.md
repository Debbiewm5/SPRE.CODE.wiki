Welcome to the SPRE.CODE wiki!

## Data organization/transformation in SPRE for statistical and data science
It should be noted that while any OT or medical data can be input into Excel, the data is often statistically transformed depending upon the OT practice area for analysis in SPRE. For data in the HEAT measure (Malone et al., 2016), the raw data for each domain was analysed as: 
```		
     HEATTOTAL/HEATStaticPosture
```
In SPRE, as statistics and data science, each participant is their own control, which means that the efficacy of data no longer depends on having a homogeneous participant pool. In this case, participants with varying comorbidities can be analysed separately as single-subjects.Total data can be taken and then analysed for a small group.  All the data is recorded in Excel, and missing data imputed where the whole of the data represents the participant’s actual results. The method used is given below:
```
Weissman-Miller, D. Holmes, W. (2015). Novel Low-Error Interpolation Method for a Fall Prevention Program Using the Single- Subject Design Statistical Model SPRE. International Journal of Current Research in Life Sciences. Vol. 4, No. 10, pp.429-435 October 21015. http://www.ijcrls.com
```
The imputation method implies that data points should either closer together or lower order of magnitude.