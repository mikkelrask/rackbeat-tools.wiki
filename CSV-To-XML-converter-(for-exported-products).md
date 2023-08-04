This is a simple utility to convert the [exportable CSV](https://helpdesk.rackbeat.com/da/knowledge/saadan-eksporterer-du-produkter) files from Rackbeat to the [XML file format](https://developer.mozilla.org/en-US/docs/Web/XML/XML_introduction). The format is widely used, and can be used to import your product data into other services if needed. 

#### The following fields are converted:
- number (varenummer)
- name (name)
- group (varegruppe)
- quantity (lagerantal)
- weight (Vægt)
- unit (enhed)
- barcode (Stregkode)
- supplier number (leverandør varenummer)

#### Mapped as folling: 
- numer => ArticleNumber
- name => Descripion
- group => BillingClass
- quantity => Quantity
- weight => Weight
- unit => Unit
- barcode => Barcode
- supplier number => ExternalArticleNumber

## Example output
```xml
<?xml version="1.0" encoding="iso-8859-1"?>
    <Articles>
        <Article>
            <ArticleNumber>12345678</ArticleNumber>
            <Owner>MR</Owner>
            <Usage>BULK</Usage>
            <Description>"Gamer Bro" - Full size KB</Description>
            <Color>Jet Black, LED multicolor/Color>
            <Quality>123</Quality>
            <PackageSetInfo>
                <PackageInfo>
                    <PackageType>1</PackageType>
                    <Quantity>1</Quantity>
                    <Unit>PCS</Unit>
                    <Weight>350</Weight>
                </PackageInfo>
            </PackageSetInfo>
            <ExpireDateHandling>0</ExpireDateHandling>
            <BarCodeInfoList>
            <BarCodeInfo>
            <BarCode>5712811441570</BarCode>
            <TypeOfBarCode>0</TypeOfBarCode>
            <Owner>MR</Owner>
            </BarCodeInfo>
            </BarCodeInfoList>
            <BillingClass>F</BillingClass>
            <ExternalArticleNumber>SG5215</ExternalArticleNumber>
            <InventoryId/>
        </Article>
    </Articles>
</xml>
```

## Dependencies
The utility uses the `pandas` library (https://pypi.org/project/pandas/) which can be installed with the following command: 
```
pip install pandas
```

The exported products should be placed in the same directory as this script when executing, and should be named `products.csv`.
The output will be named `Articles.xml`- please do note, that it will overwrite the file, should it exist when executing.

## Converting CSV to XML
When the library is installed and `products.csv` is placed in your project root, you can invoke the script with
```
python CSV2XML.py
```
