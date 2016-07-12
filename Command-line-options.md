## Standard operations

### WSDL2DCAT

| Directory                   | Format| Transformation file    | DCAT result
| ----------|---------------------------|:------:|:---------------------:|------------------------------------------: |
| ../src/files/input/wsdl     | wsdl  | ../src/files/transformation/xsl/wsdl2dcat.xsl | prefix,catalog,dataset |(service) |
| ../src/files/input/xsd      | xsd   | ../src/files/transformation/xsl/xsd2dcat.xsl | distribution (service) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/prefix_catalog_xml2dcat.xsl	| prefix and  catalog (families) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/dataset_xml2dcat.xsl	| dataset (families) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/distribution_xml2dcat.xsl	| distribution (families) |


### FAMILIES2DCAT 

| Directory                   | Format| Transformation file    | DCAT result
|---------------------------|:------:|:---------------------:|------------------------------------------: |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/prefix_catalog_xml2dcat.xsl	| prefix and  catalog (families) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/dataset_xml2dcat.xsl	| dataset (families) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/distribution_xml2dcat.xsl	| distribution (families) |