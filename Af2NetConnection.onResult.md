**Usage**  
`myConnection.onResult = function(infoObject) {`  
  `// Your code here`  
`}`

**Parameters**  
`infoObject` - A parameter defined according to the result.

**Description**  
Event handler; invoked when a server responds with a message.

**Example**  
The following example writes data about the result of a server-to-client (return) call.

`connection.onResult = function(info) {`  
  `log += 'Application status.\n';`  
  `log += 'Method: ' + info.method + '\n';`  
  `log += 'Application: ' + info.application + '\n';`  
`}`

**See also**  
[Af2NetConnection.call](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.call), [Af2NetConnection.close](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.close), [Af2NetConnection.connect](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.connect), [Af2NetConnection.onStatus](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.onStatus)
