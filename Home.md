Welcome to the XML_LangDetector wiki!
***
## What XML_LangDetector is?
XML_LangDetector is a java implemented XML element lang detector program.It uses a specific element's content and using [this](https://code.google.com/p/language-detection/) java library it injects the detected language as attribute to the specific element.
***
## Requirements
The latest jdk should be installed from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
***
## How it works
First you can download it from [here]
(https://pithos.okeanos.grnet.gr/public/QJFaFXxBKXFWSfOjsgKRc4)
.Unrar it to a convenient place in your system.The unrared package should contain the following files:

1. configure.properties file,it containts all the necessary configuration options.
2. XML_LangDetector.jar,is the executable.
3. XML_LangDetector_lib folder,contains the various API used by XML_LangDetector.jar.
4. Language profiles folder,contains all the language profiles used by the lang detection library.

### First step:Configuration
In order the LangDetector to run smoothly there is some configuation that needs to be done.
Open the configuration.properties and edit the following variables:

`detect.schema.prefix=ods` -->_**Input a schema prefix name**_.

`detect.schema.uri=http://ltsc.ieee.org/xsd/LOM` -->**_Input the schema URI_.**

`detect.elements=//ods:general/ods:title/ods:string,//ods:general/ods:description/ods:string` --> _**Input the XPath expressions that represent the element you want to lange detect. For more than one elements use comma character to separate them.**_

`detect.attribute.name=language`-->**_Input the language attribute name based on the schema used._**

`detect.lang.profiles=path_to_profiles_folder`-->_**Input the path to the language profiles folder(it is already contained in the same folder with the executeble)**_

`detect.threadPool.size=2`-->_**Input the thread pool size used for concurrent lang detection.Use with caution!**_

`detection.report=true`-->_**Input true or false whether you need a brief report of the whole lang detection process.**_

`log.file.path=path_to_logs`-->_**Input the path where the log file will be created.**_

`log.file.name=langDetection`-->**Input the filename of the log file.**

###Second Step:Run it!
After you have made all the necessary configuration, it's time to run it:

Depending on the operating system of your machine open cmd (for Windows) a bash command program(for linux),change to directory where XML_LangDetector.jar is located and enter the following:

> java -jar XML_LangDetector.jar \<INPUT FOLDER\> \<OUTPUT FOLDER\> \<BAD FOLDER\>

As you can see the XML_LangDetector.jar needs to know the **input folder** where the XMLs that will be lang detected are placed, **the output folder** where the lang detected XMLs will be stored and finally **the bad folder** where the files that couldn't be detected will be stored.

***
## Lang Detection Report
If you choose a report to be created after the whole lang detection then it will look like the following:

=========== Lang Detection Info ===========

Number of files lang detected:6  

Number of files not detected:0

=========== Elements Lang Detected=========

Element://ods:general/ods:title/ods:string, times lang detected:6

Element://ods:general/ods:description/ods:string, times lang detected:6

=========== General Info ==================

Repository:COSMOS

Date:Fri Jan 31 16:13:50 EET 2014

Duration:681 msec

Thread Pool Size:2

CPU Cores:4

===========================================

***
## Log file structure

> TIMESTAMP REPOSITORY FILENAME LANGDETECTION_ELEMENT LANGDETECTED