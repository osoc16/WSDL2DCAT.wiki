## Standard operations
Output directory is ../src/files/output/dcat
### WSDL2DCAT

| Input directory                   | Format| Transformation file    | DCAT result
| ----------|---------------------------|:------:|:---------------------:|------------------------------------------: |
| ../src/files/input/wsdl     | wsdl  | ../src/files/transformation/xsl/wsdl2dcat.xsl | prefix,catalog and dataset |(service) |
| ../src/files/input/xsd      | xsd   | ../src/files/transformation/xsl/xsd2dcat.xsl | distribution (service) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/prefix_catalog_xml2dcat.xsl	| prefix and  catalog (families) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/dataset_xml2dcat.xsl	| dataset (families) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/distribution_xml2dcat.xsl	| distribution (families) |


### FAMILIES2DCAT 

| Input Directory                   | Format| Transformation file    | DCAT result
|---------------------------|:------:|:---------------------:|------------------------------------------: |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/prefix_catalog_xml2dcat.xsl	| prefix and  catalog (families) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/dataset_xml2dcat.xsl	| dataset (families) |
| ../src/files/input/families | xml   | ../src/files/transformation/xsl/distribution_xml2dcat.xsl	| distribution (families) |

## Operations with arguments
### WSDL2DCAT and FAMILIES2DCAT
Input Directory, File type, Output directory, Transformation directory

Input Directory, File type, Output directory, Transformation directory