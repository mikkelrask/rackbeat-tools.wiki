This is a simple util to convert the [exportable CSV](https://helpdesk.rackbeat.com/da/knowledge/saadan-eksporterer-du-produkter) files from Rackbeat to the [XML file format](https://developer.mozilla.org/en-US/docs/Web/XML/XML_introduction). The format is widely used, and can be used to import your product data into other services if needed. 

## Dependencies
The utility uses the `pandas` library (https://pypi.org/project/pandas/) which can be installed with the following command: 
```
pip install pandas
```

The exported products should be placed in the same directory as this script when executing, and should be named `products.csv`.
The output will be named `Articles.xml`- please do note, that it will overwrite the file, should it exist when executing.

## Using the utility
When the library is installed and `products.csv` is placed in your project root, you can invoke the script with
```
python CSV2XML.py
```

