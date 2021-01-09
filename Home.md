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

The program consists of five modules which are located under the `src/` directory.  
The main module _retailAggregator.py_.  
The class modules _mongoConnector.py, sparkAggregator.py, converter.py_.  
And the function module _charts.py_.

The initial dataset `Online Retail.xlsx` is located under the `resources/` directory and has the following structure:
| InvoiceNo | StockCode |           Description            | Quantity |  InvoiceDate | UnitPrice | CustomerID |   Country     |
|-----------|-----------|----------------------------------|----------|--------------|-----------|------------|---------------|
|     536365|85123A     |WHITE HANGING HEART T-LIGHT HOLDER|         6| 2/1/2010 8:26|       2.55|       17850| United Kingdom|
|     536365|71053      |WHITE METAL LANTERN               |         6|12/1/2010 8:26|       3.39|       17850| United Kingdom|
|     536365|84406B     |CREAM CUPID HEARTS COAT HANGER    |         8|12/1/2010 8:26|       2.75|       17850| United Kingdom|

### Results

The results are stored in MongoDB and the charts are exported to a dedicated directory.
