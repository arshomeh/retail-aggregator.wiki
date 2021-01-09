# Welcome to the retail-aggregator wiki!

Retail-aggregator is a python program that is able to import this dataset inside a MongoDB.
Then, with the help of Spark, it's able to perform basic manipulation over the data.

The Current functionalities are the following:
  * Group all transactions by invoice.
  * Which product sold the most.
  * Which customer spent the most money.
  * The distribution of each product for each of the available countries (giving also a chart).
  * What is the average unit price.
  * The distribution of prices ((giving also a chart).
  * The ratio between price and quantity for each invoice.