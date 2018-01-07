There are three types of sample scripts:
>1> [Loading a saved config file.](#LoadConfig)  
>2> [Python Robot Framework.](#RobotFramework)  
>3> [Creating a configuration from scratch.](#CreateFromScratch)  

<a name="LoadConfig"></a>
#### Loading a saved config file

```
Description
    This sample script will load a saved .rxf file and allows you to use your saved
    config file on any testbed using different chassis and ports by using ReST APIs
    to reassign ports.  It will start traffic and get real time stats shown on the 
    terminal and optionally, you could saved the stats in a CSV file.

Sample script name:
   * LoadConfigFileRestApiIpv4.py
   * Path location: ixiaautomation/IxLoad/SampleScripts/LoadSavedConfigFile

Python Module for the sample script:
   * IxL_RestApi.py
   * Path location: Ixiaautomation/IxLoad/RestApiModules

The sample script loads the configuration file IxL_Http_Ipv4Ftp_vm_8.20.rxf, which 
is also in the same directory as the script.

There are two things that you need to modify:
    1> Port assigning
    2> Getting stats

Port assigning:
    - If you want to reassign ports, change the following values.
    - Traffic1 is the activity name and Network1 is the network name.
    - (1,1) and (2,1) are the (slot,portNumber.)

    communityPortList = {
        'chassisIp': '192.168.70.11',
        'Traffic1@Network1': [(1,1)],
        'Traffic2@Network2': [(2,1)]
    }

Getting stats:
    - To get the exact statistic names, go to IxLoad GUI and press the scriptgen button
      on the toolbar for your configuration.
    - To get the stat keyName (For this example, HTTPClient): 
      http://<IxLoad GatewayIP:8080>/api/v0/sessions/63/ixLoad/stats/HTTPClient/availableStats                                                                          
    - Then open up the scriptgen file and do a keyword search for "statlist".
      Copy and paste the names inside the square brackets.                    

    HTTPCLIENT and HTTPServer must be exact also.
    statsDict = {
        'HTTPClient': ['TCP Connections Established',
                       'HTTP Simulated Users',
                       'HTTP Concurrent Connections',
                       'HTTP Connections',
                       'HTTP Transactions',
                       'HTTP Connection Attempts'
                   ],
        'HTTPServer': ['TCP Connections Established',
                       'TCP Connection Requests Failed'
                    ]                                                                          
    }

```    

<a name="RobotFramework"></a>
#### Python Robot Framework
```
Sample script path:
   * Path location: ixiaautomation/IxLoad/SampleScripts/PythonRobot/Samples
   
Python Module for the sample script:
   * Path location: ixiaautomation/IxLoad/SampleScripts/PythonRobot
```

<a name="CreateFromScratch"></a>
#### Creating configurations from scratch
```
Sample script path:
   * Path location: ixiaautomation/IxLoad/SampleScripts/RestApiFromScratch
   
Python Module for the sample script:
   * IxLoadUtils.py & IxRestUtils.py
   * Path location: ixiaautomation/IxLoad/SampleScripts/RestApiFromScratch/Utils
```

