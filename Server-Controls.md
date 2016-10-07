There is not too much to the server, but here is a summary of what everything does:

|Control|Description|
|:------|:----------|
|‘Start’ button | Starts the WebSocket server.|
|‘Stop’ button | Stops the WebSocket server and writes memory to disk.|
|‘Variable’ combo box | Selects which variable to modify on the microcontroller side. There is currently only a single variable available: LED.|
|‘Value’ combo box | Value of the variable to send to the microcontroller. This must be a number.|
|‘Address’ combo box | Address of the microcontroller to send data to. When set to ‘All’, all known microcontrollers will receive the ‘Value’ for the selected ‘Variable’.|
|‘Send Command to IoTD’ | Send the data to the microcontroller(s).|
|‘IoT Monitor’ | Graphical display of the data coming from the microcontrollers|

Next: [https://github.com/zamons/PythonWebSocketServer/wiki/Tour-of-the-Code](Tour of the Code)...