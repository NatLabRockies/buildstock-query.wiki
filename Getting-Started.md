# Setup AWS credentials

If you haven't already, please [setup your AWS credentials](https://github.com/NREL/buildstock-query/wiki/AWS-setup) before proceeding. 

# Get started

To get started, import the BuildStockQuery class and initialize a run object. 

```python
from buildstock_query import BuildStockQuery
my_run = BuildStockQuery(workgroup='rescore',
                         db_name='euss-final',
                         table_name='euss_res_final_2018_550k_20220901')

```
The workgroup, db_name and table_name can be found from the Athena console as shown in the highlight below.

<img width="800" alt="image" src="https://github.com/NREL/buildstock-query/assets/12487392/7b94c9c1-9a67-47cd-a766-1c9bb03545d0">

If [`skip_reports`](https://nrel.github.io/buildstock-query/#buildstock_query.BuildStockQuery) is not set to True, the run object initialization will print a upgrade report and verify the integrity of the simulation result. 

Here is an example upgrade report for the table above:
```
         fail  unapplicable  success     Sum  Applied %  no-chng  bad-chng  \
upgrade                                                                      
0        1084             0   548916  550000        0.0        0         0   
1           1         17092   531823  548916       96.9     6097       949   
2           2         12117   536797  548916       97.8     6527       879   
3           0           656   548260  548916       99.9      807     29954   
4           0           656   548260  548916       99.9        4     20705   
5         107         16653   532156  548916       97.0      819     47818   
6           1          3584   545331  548916       99.3       31      2757   
7           2        148335   400579  548916       73.0     4169      7603   
8           3             0   548913  548916      100.0        2      6456   
9           0             0   548916  548916      100.0        1      5443   
10          0             0   548916  548916      100.0        1      5310   

         ok-chng  true-bad-chng  true-ok-chng  null     any  no-chng %  \
upgrade                                                                  
0              0              0             0     0       0        0.0   
1         524777            277        525480     0  531823        1.1   
2         529391            354        529940     0  536797        1.2   
3         517499          19686        527777     0  548260        0.1   
4         527551          14086        534173     0  548260        0.0   
5         483519          32460        498885     0  532156        0.2   
6         542543           1980        543329     0  545331        0.0   
7         388807           4177        392234     0  400579        1.0   
8         542455           3494        545418     0  548913        0.0   
9         543472           3102        545813     0  548916        0.0   
10        543605           3039        545876     0  548916        0.0   

         bad-chng %  ok-chng %  true-ok-chng %  true-bad-chng %  
upgrade                                                          
0               0.0        0.0             0.0              0.0  
1               0.2       98.7            98.8              0.1  
2               0.2       98.6            98.7              0.1  
3               5.5       94.4            96.3              3.6  
4               3.8       96.2            97.4              2.6  
5               9.0       90.9            93.7              6.1  
6               0.5       99.5            99.6              0.4  
7               1.9       97.1            97.9              1.0  
8               1.2       98.8            99.4              0.6  
9               1.0       99.0            99.4              0.6  
10              1.0       99.0            99.4              0.6  
Annual and timeseries tables are verified to have the same number of buildings.
All buildings are verified to have the same number of (35040) timeseries rows.
```

The report is generated using [get_success_report](https://nrel.github.io/buildstock-query/report_query.html#buildstock_query.report_query.BuildStockReport.get_success_report) function. The various columns have the following meaning:

```
fail: Number of buildings for which the simulation failed.
unapplicable: Number of buildings to which the upgrade didn't apply.
success: The number of buildings for which the upgrade applied and simulation completed successfully. No simulation is run for unapplicable buildings.
sum: Sum of the first three columns.
applied %: Success / Sum * 100 %.
no-chng: Number of successful simulation that didn't have any change in values for any enduses.
bad-chng: Number of successful simulation that had bad changes. It's considered a bad change if none of the fuel has any reduction in energy consumption, and at least one fuel has an increase in energy consumption.
ok-chng: Count of successful simulation that are neither no-chng nor bad-chng.
true-bad-chng: Count of only those bad changes in which neither of the umnet cooling/heating hours decreased. In other words, the increase in energy consumption in one of the fuel type (often electricity - for electrification upgrades) didn't result in improvement of cooling/heating umnet hours. Only works when unmet hours are available. 
true-ok-chng: Adjustment of ok-chng after using true-bad-chng instead of bad-chng
null: Included for testing/integrity-checking purpose. It refers to number of buildings that are are neither no-chng, not bad-chng nor ok-chng. It should always be zero.
any: Sum of the no-chng + bad-chng + ok-chng. Refers to any change (including no-change).
x-chng: The percentage form of the change calculated by using success count as the base.
```

In addition, the initialization function also [checks the integrity](https://nrel.github.io/buildstock-query/report_query.html#buildstock_query.report_query.BuildStockReport.check_ts_bs_integrity) of timeseries and baseline table. Namely,

1. Whether the annual and timeseries table have the same number of buildings or not. In all healthy runs, they should, but sometimes, when things don't get properly uploaded, or BuildStockBatch crashes/encounter error when writing timeseries/annual result files, they could be different. This check helps catch such issues early.

2. Whether all buildings in timeseries have same number of rows and what the number of rows is. Healthy runs are supposed to have this to be the case, and should have 8760 (or 8784 for leap year) rows for hourly simulation, or 35040 (or 35136 for leap year) for 15-min resolution simulation. This check helps catch issues with timeseries data.

## Note about connecting to ComStock result
In order to hookup BuildStockQuery with ComStock result, you will need to pass an extra `buildstock_type` argument to the constructor.

```python
my_run = BuildStockQuery(workgroup=...,
                         db_name=...,
                         table_name=...,
                         buildstock_type='comstock'
                        )
```

## Note about connecting to published dataset
By default, BuildStockQuery expects the Athena database/tables structure to be of the format that [BuildStockBatch](https://github.com/NREL/buildstockbatch) uploads. However, published [ResStock dataset](https://resstock.nrel.gov/datasets) and [ComStock dataset](https://nrel.github.io/ComStock.github.io/docs/data/published_datasets.html) that are hosted in [OEDI](https://data.openei.org/s3_viewer?bucket=oedi-data-lake&prefix=nrel-pds-building-stock%2Fend-use-load-profiles-for-us-building-stock%2F) use structures that are different. In order to connect with such dataset, (after you have created / have access to Athena tables created from those dataset - [link](https://www.youtube.com/watch?v=qSR1MFpSiro) to video on how to do that), you can pass an extra `db_schema` argument to the constructor. 


```python
my_run = BuildStockQuery(workgroup=...,
                         db_name=...,
                         table_name=...,
                         buildstock_type='comstock',
                         db_schema='comstock_oedi',
                        )
```

Here is the set of buildstock_type and db_schema that are available and their relationship.

| Buildstock Type | Default DB Schema  | Alternative DB Schemas |
|-----------------|--------------------|------------------------|
| resstock        | resstock_default   | resstock_oedi          |
| comstock        | comstock_default   | comstock_oedi          |
