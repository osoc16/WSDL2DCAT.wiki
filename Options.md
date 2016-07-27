## Standard operations
Output directory is **../files/output/dcat**.

| Input directory                   | Format| Transformation file    | DCAT result
| ----------|---------------------------|------|---------------------|------------------------------------------ |
| ../files/input/wsdl     | wsdl  | ../files/transformation/xsl/wsdl2dcat.xsl | prefix,catalog and dataset |(service) |
| ../files/input/xsd      | xsd   | ../files/transformation/xsl/xsd2dcat.xsl | distribution (service) |
| ../files/input/families | xml   | ../files/transformation/xsl/prefix_catalog_xml2dcat.xsl	| prefix and  catalog (families) |
|  | xml   | ../files/transformation/xsl/dataset_xml2dcat.xsl	| dataset (families) |
|  | xml   | ../files/transformation/xsl/distribution_xml2dcat.xsl	| distribution (families) |



## Options 

| Argument | Description| Values|
|-------------------|-------------------------------------------------------------------- |-------|
| InputDirectory  | Directory with wsdl, xsd or xml files who need to be translated. | |
| Format | File types needed for the input files in the input directory. | wsdl or xsd |
| OutputDirectory | Directory where translated dcat files will be stored.	| |
| TranslationDirectory | Directory with the xsl transformation files | |
| Required files directory| Directory with the input, output and stylesheet directory| |

![BAT CMD example](https://s31.postimg.org/k0xhutt0r/cmd_options.png)

