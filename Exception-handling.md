#Exception handling 

##Arguments
###Input and output directory
* When the directory can't be found it will be created.
* If the argument is not a legit path the directory will not be created.

Logger output:
```
java.lang.IllegalArgumentException: The argument (...) is not a directory
	at com.fedict.wsdl2dcat.Converter.createDirectoryIfNeeded(Converter.java:203)
	at com.fedict.wsdl2dcat.Converter.convertToDCAT(Converter.java:150)
	at com.fedict.wsdl2dcat.Converter.convertToDCAT(Converter.java:101)
	at com.fedict.wsdl2dcat.Converter.convertToDCAT(Converter.java:89)
	at com.fedict.wsdl2dcat.WSDL2DCAT.main(WSDL2DCAT.java:46)
```
###File type
* If there aren't files in the input directory with the file type there won't be a conversion.

Logger output:
```
java.lang.IllegalArgumentException: No qq file found in directory: C:\fedict\WSDL2DCAT\src\files\Input\WSDL
	at com.fedict.wsdl2dcat.Converter.convertToDCAT(Converter.java:154)
	at com.fedict.wsdl2dcat.Converter.convertToDCAT(Converter.java:101)
	at com.fedict.wsdl2dcat.Converter.convertToDCAT(Converter.java:78)
	at com.fedict.wsdl2dcat.WSDL2DCAT.main(WSDL2DCAT.java:42)
```
