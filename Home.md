Welcome to the XML_LangDetect wiki!
***
## What XML_LangDetect is?
XML_LangDetect is a java implemented XML element lang detector program.It uses a specific element's content and using [this](https://code.google.com/p/language-detection/) java library it injects the detected language as attribute to the specific element.
***
## Requirements
The latest jdk should be installed from [here](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
***
## How it works
First you should download it from [here]
(https://pithos.okeanos.grnet.gr/public/4LbKI3Az1CqwY5czjeXrJ3)
Unrar it to a convenient place in your system.The unrared package should contain the following files:

1. configure.properties file,it containts all the necessary configuration options.
2. XML_LangDetector.jar,is the executable.
3. XML_LangDetector_lib folder,contains the various API used by XML_LangDetector.jar.
4. Language profiles folder,contains all the language profiles used by the lang detection library.

### First step:Configuration
In order the LangDetector to run smoothly there is some configuation that needs to be done.
Open the configuration.properties and edit the following variables:

`detect.schema.prefix`=ods
detect.schema.uri=http://ltsc.ieee.org/xsd/LOM
detect.elements=//ods:general/ods:title/ods:string,//ods:general/ods:description/ods:string
detect.attribute.name=language

detect.lang.profiles=path_to_profiles_folder

detect.threadPool.size=2

#Detection report section
detection.report=true

#logging information
log.file.path=path_to_logs
log.file.name=langDetection
