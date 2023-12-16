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
