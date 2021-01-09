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

# charts
`def PlotPriceDistribution(df=None, path=None):`
* Takes the Pandas DataFrame and creates the price distribution charts. Since the data is too large it creates chars per 100 data. And stores the charts under the `path` directory.

`def PlotProductsDistributionPerCountries(df=None, path=None):`
* Takes the Pandas DataFrame and creates the products distribution chart for each country. And stores the charts under the `path` directory.

>Note: In `PlotProductsDistributionPerCountries()` function I used a static size for the figure dimensions. As a result in some charts, the labels are overlapped. It could be fixed by splitting the data, as in the `PlotPriceDistribution()`, but this would create too many charts.

# retailAggregator
This is the main module. It converts the dataset to CSV then creates the database with the name **Online_Retail** and stores the dataset to the collection **Retail** using mongoConnector. Then it uses the sparkAggregator to perform the data manipulation.
Afterward, it stores the aggregated data to MongoDB under the relevant collections and generates the charts.