# Usage
## Pre-requirements
To use this tool you need an environment with Java Development Kit (JDK) installed.
Next, you'll need an IDE like Netbeans, IntelliJ, ... for compiling and running the tool.

## Using compiled JAR
After cloning the project, compile and run one time.   
Inside the folder C:\Fedict\WSDL2DCAT\target you'll find **uber-WSDL2DCAT-1.0-SNAPSHOT.jar**   
Copy it for example to Desktop.   
Open CMD or bash depending on the OS you are using.   
Use the following command:    
`java -cp uber-WSDL2DCAT-1.0-SNAPSHOT.jar com.fedict.wsdl2dcat.WSDL2DCAT [inputDirectory|format|outputDirectory]`   
![JAR CMD example](https://s31.postimg.org/77gwhlvsb/JARcmd_Example.png)
## Using provided BAT file 
To make it easier, we've made a BAT file called **WSDL2DCAT.bat** (Windows only :zap:).   
It can be found in the root: C:\Fedict\   
Copy it to Desktop together with **uber-WSDL2DCAT-1.0-SNAPSHOT.jar** +   
**files** folder inside C:\Fedict\WSDL2DCAT\src\   
To use it, simply double click on WSDL2DCAT.bat and you'll be welcomed by oldskool CMD UI.   
![BAT CMD example](https://s32.postimg.org/h5mjwy09h/BATcmd_Example.png)

requirements: Directory files/Transformation/XSL on the same level as the bat-file.

## Inside IDE
### Steps for using (default)
1. Put the WSDL, XSD or FAMILIES which you want to convert in their respective folders.
2. Run the tool.
3. If everything goes well, you'll find DCAT files in the DCAT folder.

```
WSDL2DCAT
    └───src
        ├───files
        │   ├───Input
        │   │   ├───FAMILIES
        │   │   ├───WSDL
        │   │   └───XSD
        │   ├───Output
        │   │   └───DCAT
        │   └───Transformation
        │       └───XSL
        └───main
            └───java
                └───com
                    └───fedict
                        └───wsdl2dcat

```
Note: The above steps only applies for default usage.