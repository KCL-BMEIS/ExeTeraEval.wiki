# ExeTeraEval

This repository contains the scripts used to benchmark ExeTera, Pandas, Dask and PostgreSQL relative to each other. It contains scripts for generating artificial data, and running benchmarks on both artificial and real data.

## Import scripts

These scripts are used to import data from csv to hdf5. The data used in official benchmarks is the Covid Symptom Study, a copy of which (with the exception of a few fields containing identifiable information) can be obtained by through the [Health Data Gateway](https://www.healthdatagateway.org/) by searching for 'Covid Symptom Study'.

### ExeTera import

ExeTera import is performed using ExeTera's `import` command, details of which can be found on the [ExeTera wiki](https://github.com/kcl-bmeis/exetera.git)



