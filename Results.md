### Aggregation results
After running the program The results are stored in MongoDB.  
Initially, it creates the database Online_Retail and loads the dataset to the Retail collection.  
After each aggregation, it stores the aggregated data in a new collection. The collections are the following:
* _GroupByInvoice

* _MostSoldProduct

* _TheCustomerWithMostExpenses

* _ProductsDistributionPerCountries

* _AvgUnitPrice

* _PriceDistribution

* _PriceQuantityRatioPerInvoiceNo

In order to inspect these collections, you can connect to the localhost Mongo database.

### Charts
The charts are generated under the `charts/ProductsDistributionPerCountries/` and the `charts/PriceDistribution/` directories.  
In order to view the charts, you can copy the files from the docker to your host machine by running:
```sh
$ docker cp <container_name>:/app/charts/PriceDistribution/ ./charts/
```