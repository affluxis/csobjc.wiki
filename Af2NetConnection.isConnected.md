**Usage**  
`[myConnection isConnected]`

**Description**  
Read-only property; a Boolean value indicating whether the client is connected to the server (`YES`) or not (`NO`) through the specified connection. Whenever a connection is made or closed, this property is set.

**Example**  
The following example is attached to a toggle push button. When the user clicks the button, if the user is connected to the server, the connection is closed. If the user is not connected, a connection is established.

`- (void)onCLick {`  
  `if([connection isConnected] == YES) {`  
    `[connection close]; `  
  `} else {`  
    `[connection connect:myURI];`  
  `}`  
`}`

**See also**  
[[Af2NetConnection close]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.close), [[Af2NetConnection connect]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.connect), [[Af2NetConnection onStatus]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.onStatus)
