WSDL2DCAT command line options

| Arguments | Directory                   | Format| Transformation file    | DCAT result
| ----------|:---------------------------:|:------:|:---------------------:|------------------------------------------: |
| 0         | ../src/files/input/wsdl     | wsdl  | ../src/files/transformation/xsl/wsdl2dcat.xsl | prefix,catalog,dataset |(service) |
| 0        | ../src/files/input/xsd      | xsd   | ../src/files/transformation/xsl/xsd2dcat.xsl | distribution (service) |
| 0        | ../src/files/input/families | xml   | ../src/files/transformation/xsl/prefix_catalog_xml2dcat.xsl	| prefix and  catalog (families) |
| 0        | ../src/files/input/families | xml   | ../src/files/transformation/xsl/dataset_xml2dcat.xsl	| dataset (families) |
| 0        | ../src/files/input/families | xml   | ../src/files/transformation/xsl/distribution_xml2dcat.xsl	| distribution (families) |