# Usage
## Pre-requirements
To use this tool you need an environment with an up-to-date Java Development Kit (JDK).

## Using compiled JAR

Inside the folder Fedict\WSDL2DCAT\target you'll find **uber-WSDL2DCAT-1.0-SNAPSHOT.jar**     
Open CMD or bash depending on your OS.   
Use the following command:    
`java -cp uber-WSDL2DCAT-1.0-SNAPSHOT.jar com.fedict.wsdl2dcat.WSDL2DCAT`   
You'll be welcomed by oldskool CMD UI.   
![BAT CMD example](https://s32.postimg.org/h5mjwy09h/BATcmd_Example.png)

## Using provided BAT file 
To make it easier for you, we've made a BAT file called **WSDL2DCAT.bat** (Windows only :zap:).   
It can be found in the root: Fedict\. 
If you want to use it elsewhere copy the bat-file together with **uber-WSDL2DCAT-1.0-SNAPSHOT.jar** +   
**files** folder.

Requirements: Directory files/Transformation/XSL on the same level as the bat-file.

## Inside IDE
### Steps for using (default)
1. Put the WSDL, XSD or FAMILIES which you want to convert in their respective folders.
2. Run the tool.
3. If everything goes well, you'll find DCAT files in the DCAT folder.

```

fedict
└───files
    ├───Input
    │   ├───FAMILIES
    │   ├───WSDL
    │   └───XSD
    ├───Output
    │   └───DCAT
    └───Transformation
        └───XSL


```
