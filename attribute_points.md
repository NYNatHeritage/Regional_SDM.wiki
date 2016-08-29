Some notes on this script:

1. The sqlite database is the perfect place to store extra information about the environmental variables. What is relevant here is whether each variable is continuous or categorical. Generally speaking we want values to be interpolated for continuous data and not interpolated for categorical. So I've added an extra field to the the sqlite db (SDM_lookupAndTracking.sqlite, table: lkpEnvVars) named `dataType` which can be populated with either `continuous` or `categorical`. 

