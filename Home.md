Welcome to the com.castsoftware.uc.osbwebservices wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support for **Oracle Service Bus** (mostly web services). It allow to identify transactions, and thus compute Function Points.

# In what situation should you install this extension?
When your application is made of Oracle Service Bus configuration **and** .wsdl and XXX files are delivered. This extension will **analyze these WSDL and Z source files** and perform links X and Y.


# OSB versions compatibility

This extension is compatible with following versions of OSB:

| OSB version   | Supported | Comment |
| -----------------|:---------:|:--------|
| XQuery 1.0          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| XQuery 3.0          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| XQuery 3.1          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |


# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.7, and will be also in future versions.
It relies on Universal Analyzer and Extension SDK.

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered, this extension is integrated to the normal process of a Universal analysis.
Since it does not bring its own discoverer, AIA need to **add manually a new Analysis Unit**, for Universal Analyzer, and select **_XQuery _**language as well as root of source files.

![Manual AU configuration](https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/UA%20XQuery%20AU%20manual%20creation%20in%20CMS.png)


# Operation instructions

## Source preparation and analysis configuration instructions
none.        
OSB files will be analyzed where there live.


## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save OSB objects in the Analysis Service.
  * This task produces a log file, accessible from CMS GUI, and important to check.                 

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'XXXXX' has been detected         

Following Warning messages is harmful in some case: you should investigate them 
> Warning	MODULMSG ; Job execution	Extension com.castsoftware.uc.osbwebservices has encountered an issue : 
Internal problem.

Following Warning messages are harmful in some case: you should investigate them         
> Warning	MODULMSG ; Job execution	end of string ''' not found        
> Warning	MODULMSG ; Job execution	File skipped : D:\CASTMS\Deploy_826\TC10\XQ\foo.xq

* Check Analysis Unit content
  * Check at least that the number of XQuery Module is equal with the DMT package content (number of .xq files)
  * Check that you have a decent number of XQuery Function if you have Library Modules or Main Modules declaring XQuery Functions.
In case of mismatch, there is likely a parsing error.
    
Sample AU content:

![Sample AU content with the 2 object types](https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/XQuery%20AU%20content.png)


# What results can you expect?

Custom objects will be created in Analysis Service as follow:

## List of custom objects
| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 2106007     |<img src="https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/XQuery_Module.ICO" alt="Module" width="32" height="32"> |XQuery Module         |
| 2106008     | <img src="https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/XQuery_Function.ICO" alt="Function" width="32" height="32">  |XQuery Function       |

## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| calllink        | XQuery Function |  XQuery Function |  (Not yet available)                                           |

## Sample graphical view in Enlighten

![Sample Graphical View](https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/EN_GV_XQuery%23001.png)

New quality rules will be visible in CAST Dashboards.

## List of quality rules
| ID          | Quality Rule name                                                                                       | 
| ------------|:--------------------------------------------------------------------------------------------------------|
| 2106000     | XQuery: StrongTypingInModuleVariableCheck                                                               |
| 2106002     | XQuery: StrongTypingInFunctionDeclarationCheck                                                          |
| 2106004     | XQuery: XQueryVersionCheck                                                                              |

They are contributing to 2 different Technical Criteria as follow:

## List of quality rules - per technical criteria

none                                                              |



# Known issues

- bla


# Limitations and potential enhancements

- Add support for other OSB file extensions : 

