**Step 1:** Create a folder named "client_wsdl_files" (Generating Stubs)

**Step 2:** In Commandprompt ,provide the following commands (wsimport is a part of Java SE,no external jar required) (Generating Stubs)

|Requirement|Wsdl Syntax|
|--|--|
|Generate Class files only|wsimport _REMOTE_WSDL_URL_|
|Generate Java files and Class files | wsimport -keep -s  _JAVA_CHECKOUT_DIRECTORY_NAME_     _REMOTE_WSDL_URL_ 

Ex: 

wsimport http://www.dneonline.com/calculator.asmx?wsdl

wsimport -keep -s src http://www.dneonline.com/calculator.asmx?wsdl

**Step 3:** From Wsdl make a note of Service name and Port name specified in wsdl
 