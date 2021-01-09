A brief description of each module.

# retailAggregator
This is the main module. It converts the dataset to CSV then creates the database with the name **Online_Retail** and stores the dataset to the collection **Retail** using mongoConnector. Then it uses the sparkAggregator to perform the data manipulation.
Afterward, it stores the aggregated data to MongoDB under the relevant collections and generates the charts.
Before generating the figures it asks for verification, so you'll need to interact with the program.

# converter
`def __init__(self, filePath=None):`  
* Takes the path to the .xlsx file and creates the path to .csv under the same directory as the initial file.

`def XlsxToCsv(self):`
* Converts the xlsx file to CSV

# mongoConnector
`def __init__(self, dbName=None, collectionName=None):`
* Initializes connection configurations with MongoDB. Then creates the database with the name dbName and the collection collectionName.

`def LoadData(self, filePath=None):`
* Reads the data from the CSV file, filters out the null rows, and loads the data to the database.

`def InsertMany(self, viewName=None, df=None):`
* Inserts by once the content of the DataFrame to the new collection with the name viewName.

`def InsertOne(self, viewName=None, jsonStrings=None):`
* Inserts one by one the content of the jsonStrings tuple to the new collection with the name viewName.

>Note: The `InsertOne()` function is used to store the data in a prettier way.

# sparkAggregator
`def __init__(self, Load=True):`
* Initializes connection configurations to MongoDB and load the data from MongoDB to spark data frame. Or creates an empty list based on the `Load` parameter (for testing purposes).

`def Division(self, Quantity=None, UnitPrice=None):`
* Calculates the division of the columns UnitPrice over Quantity.

`def Multiplication(self, Quantity=None, UnitPrice=None):`
* Calculates the multiplication of the columns UnitPrice and Quantity.

`def GroupByInvoice(self):`
* Returns the total transaction numbers for each invoice.

`def MostSoldProduct(self):`
* Returns the StockCode and the total Sold Amount of the most sold product. Here we take the abs value of the Quantity. Because the negative Quantity means refound and not return.

`def TheCustomerWhoSpendMost(self):`
* Returns the CustomerID and the Total Expenses of the customer who spends the most money. Here we take the given value of the Quantity to compute the expenses with the refound.

`def ProductsDistributionPerCountries(self):`
* Returns the StockCode and the Sold Amount of each product for each of the available countries. Again we take the abs value for the Quantity.

`def AvgUnitPrice(self):`
* Return the average unit price. Here we have to remove the duplicated produces and then compute the avg unit price.

`def PriceDistribution(self):`
* Return the Sold Amount of the products for each Unit Price.

`def PriceQuantityRatioPerInvoiceNo(self):`
* Return the price over quantity ratio for each Unit Price per Invoice

# charts
`def PlotPriceDistribution(df=None, path=None):`
* Takes the Pandas DataFrame and creates the price distribution charts. Since the data is too large it creates chars per 100 data. And stores the charts under the `path` directory as JPG files.

`def PlotProductsDistributionPerCountries(df=None, path=None):`
* Takes the Pandas DataFrame and creates the products distribution chart for each country. And stores the charts under the `path` directory as JPG files.

>Note: In `PlotProductsDistributionPerCountries()` function I used a static size for the figure dimensions. As a result in some charts, the labels are overlapped. It could be fixed by splitting the data, as in the `PlotPriceDistribution()`, but this would create too many charts. Or making the figure dimensions dynamic based on the data size, but in this case, at least my machine was not able to render the figures.
