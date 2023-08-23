**Usage**  
`myConnection.onStatus = function(infoObject) {`  
  `// Your code here`  
`}`

**Parameters**  
`infoObject` - A parameter defined according to the status message.

**Description**  
Event handler; invoked when a status change or error is posted for the `Af2NetConnection` object. If you want to respond to this event handler, you must create a function to process the information object sent by the server.

**Example**  
The following example writes data about the connection to a log file.

`reconnection.onStatus = function(info) {`  
  `log += 'Recording stream status.\n';`  
  `log += 'Event: ' + info.code + '\n';`  
  `log += 'Type: ' + info.level + '\n';`  
  `log += 'Message: ' + info.descript + '\n';`  
`}`

**See also**  
[Af2NetConnection.call](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.call), [Af2NetConnection.close](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.close), [Af2NetConnection.connect](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.connect), [Af2NetConnection.onResult](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.onResult)
