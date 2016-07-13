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
`java -cp uber-WSDL2DCAT-1.0-SNAPSHOT.jar com.fedict.wsdl2dcat.WSDL2DCAT`   
![JAR CMD example](https://drive.google.com/open?id=0B1x0q3aeixOfZ242T2RIWWpRSWM)
## Inside IDE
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