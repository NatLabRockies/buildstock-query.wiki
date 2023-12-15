# Setup AWS credentials

1. Install the AWS CLI version 2

Configure the AWS CLI. (Don’t type the $ in the example.)

You may need to change the Athena Engine version for your query workgroup to v2 or v3.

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
