All the modules' functionalities (except the main module retailAggregator.py) are covered by pytest. 
The python test files are located under the directory `test/`. The tests are basic and covering both success and failure cases.
Inside the directory, `test/files/` are various files that are used to perform the tests.

>Note: The tests for mongoConnector are using the mongomock package.

To run the tests for each module individually use the command `python -m pytest --cov <module name> test_<module name>.py`.  
Or run the `python -m pytest --cov=../src` to run all the tests together. Which will show the following results.
```sh
----------- coverage: platform linux, python 3.7.9-final-0 -----------
Name                           Stmts   Miss  Cover
--------------------------------------------------
/app/src/charts.py                46      5    89%
/app/src/converter.py             21      0   100%
/app/src/mongoConnector.py        50      1    98%
/app/src/retailAggregator.py      36     36     0%
/app/src/sparkAggregator.py       72      5    93%
--------------------------------------------------
```

>Note: The only meaningful test for charts that I could think of are the once that check if the JPG files are generated.
