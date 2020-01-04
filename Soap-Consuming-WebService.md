**Step 1:** Create a folder named "client_wsdl_files"

**Step 2:** In Commandprompt ,provide the following commands (wsimport is a part of Java SE,no external jar required)

|Requirement|Wsdl Syntax|
|--|--|
|Generate Class files only|wsimport _REMOTE_WSDL_URL_|
|Generate Java files and Class files | wsimport -keep -s  _JAVA_CHECKOUT_DIRECTORY_NAME_     _REMOTE_WSDL_URL_ 

Ex: 

wsimport http://www.dneonline.com/calculator.asmx?wsdl

wsimport -keep -s src http://www.dneonline.com/calculator.asmx?wsdl


**Step 3:** 