# Usage

## Prerequirements
To use this tool you need an environment with Java Development Kit (JDK) installed.
Next, you'll need an IDE like Netbeans, IntelliJ, ... for compiling and running the tool.

## Steps for using (default)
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