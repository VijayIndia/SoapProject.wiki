**Step 1:** Create a folder named "client_wsdl_files" (Generating Stubs)

**Step 2:** In Commandprompt ,provide the following commands (wsimport is a part of Java SE,no external jar required) (Generating Stubs)

|Requirement|Wsdl Syntax|
|--|--|
|Generate Class files only|wsimport _REMOTE_WSDL_URL_|
|Generate Java files and Class files (Preferred) | wsimport -keep -s  _JAVA_CHECKOUT_DIRECTORY_NAME_     _REMOTE_WSDL_URL_ 

          Ex:
          wsimport http://www.dneonline.com/calculator.asmx?wsdl
          wsimport -keep -s src http://www.dneonline.com/calculator.asmx?wsdl

**Step 3:** 

Now import the generated java files from the wsdl into our project

**Step 4:** 

From Wsdl make a note of Service name and Port name specified in wsdl

![Service_Port_Name](https://user-images.githubusercontent.com/15185122/71773326-49102b00-2f10-11ea-9242-67ae65427e28.png)

**Step 5:** 

Create object for the 'Service' and then get the reference for PortType 
    
        Calculator calculatorObj=new Calculator();//Creating Object for the Service
        CalculatorSoap calculatorSoap=calculatorObj.getCalculatorSoap();//Getting Reference from PortType
        int addition=calculatorSoap.add(1,2);//Using PortType Reference to call the Operations
 
