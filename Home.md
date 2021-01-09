# Welcome to the retail-aggregator wiki!

Retail-aggregator is a python program that is able to import a given dataset inside a MongoDB.  
Then, with the help of Spark, it's able to perform basic manipulation over the data.

The Current functionalities are the following:
  * Group all transactions by invoice.
  * Which product sold the most.
  * Which customer spent the most money.
  * The distribution of each product for each of the available countries (giving also a chart).
  * What is the average unit price.
  * The distribution of prices (giving also a chart).
  * The ratio between price and quantity for each invoice.

## Files

The program consists of five modules which are located under the <code>src/</code> directory.  
The main module _retailAggregator.py_.  
The class modules _mongoConnector.py, sparkAggregator.py, converter.py_.  
And the function module _charts.py_.

### Results

The results are stored in MongoDB and the charts are exported to a dedicated directory.
