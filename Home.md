Welcome to the com.castsoftware.uc.dartflutter wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [List of links with other objects](#linksother)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for the DART Language.

<a name="situation"></a>
# In what situation should you install this extension?
If your application contains DART source code and you want to view these object types and their links with other objects, then you should install this extension.
Dart source files are with file extension *.dart.

Use Cases of Extension:
- Function Point Counting
- Application Discovery in Imaging
- Quality 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3, and will be also in future versions.
It relies on UA and Extension SDK.   
Furthermore, it has been tested with:    
- CAST AIP 8.3.49  

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.


<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions

The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:
The source code for Dart  need to be delivered with the following file extensions:

|Source Code Type                   | Required Extension |  Mandatory/Optional | Comments   |
| --------------------------------- | ----------------- |  ------------------ | -------------   |
| DART Source files           | *.dart   | Mandatory   | N/A   |



<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio using a User Defined UA Job by Selecting DART from the technology list.



Add the following lines in the code-scanner-config.xml file and restart console services.

        <discoverer extensionId="com.castsoftware.labs.dartflutter" dmtId="dartfilediscoverer"

                    fileExtensions=".DART;.dart" label="Dart Files"/>

<a name="checks"></a>

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
# What results can you expect?

The following objects will be displayed in CAST Enlighten.

|Object ID   |Object Type   | Description |  
| ----------------|:----------------|:----------------|
|DARTFLUTTERAbstractClass|DARTFLUTTER Abstract Class|
|DARTFLUTTERClass|DARTFLUTTER Class|
|DARTFLUTTERMethodFunction|DARTFLUTTER Method or Function|
|DARTFLUTTERVariable|DARTFLUTTER Variable|
|DARTFLUTTERLambda|DARTFLUTTER Lambda Function|
|DARTFLUTTERWidget|DARTFLUTTER Widget|
|DARTFLUTTERUntVariable|DARTFLUTTER Untyped Variable|
|DARTFLUTTERUntMethodFunction|DARTFLUTTER Untyped Method or Function|

 
This translates to the following in CAST Enlighten: 

<a name="links"></a>
# List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|


<a name="linksother"></a>
# List of links with other  objects
| link type       | Caller type    | Callee type     | Comment                                                         | 
| ----------------|:---------------|:----------------|:----------------------------------------------------------------|
|includeLink      |SourceFile	   |DARTFLUTTERClass| 																   |   
|  		          |          	   |DARTFLUTTERAbstractClass| |   
|  		          |          	   |DARTFLUTTERMethodFunction| |   
|  		          |          	   |DARTFLUTTERVariable| |   
|  		          |          	   |DARTFLUTTERUntVariable| |   
|  		          |          	   |DARTFLUTTERUntMethodFunction| |   
|inheritExtendLink|DARTFLUTTERClass|DARTFLUTTERClass| |   
|  		          |          |DARTFLUTTERAbstractClass| |   
|accessLink|DARTFLUTTERMethodFunction|DARTFLUTTERClass| |   
|  		   |DARTFLUTTERUntMethodFunction          |DARTFLUTTERAbstractClass| |   
|callLink|DARTFLUTTERClass|DARTFLUTTERClass|Some searches to super calls and deep references from|   
|  		 |DARTFLUTTERAbstractClass|DARTFLUTTERMethodFunction|methods to their children variables are suppressed to|   
|  		 |DARTFLUTTERMethodFunction|DARTFLUTTERVariableimprove performances. They can be reactivated by means of|   
|  		 |DARTFLUTTERUntMethodFunction|DARTFLUTTERUntVariable|flags in Python sources.|   
|  		 |DARTFLUTTERWidget|DARTFLUTTERUntMethodFunction| |   
|  		 |DARTFLUTTERLambda|| |   
                                                  |


<a name="graphical"></a>
# Sample graphical view in Enlighten


<a name="rules"></a>
# List of quality rules




<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.
