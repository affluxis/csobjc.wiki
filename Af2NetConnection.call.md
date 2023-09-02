**Usage**  
`[myConnection call:remoteMethod [, resultBool, pN]]`

**Parameters**  
`remoteMethod` - A parameter assigned to a callable object instance on the server.  
`result` - A boolean value to specify if a `[Af2NetConnection onResult]` event handler to be called on server return of the call. If you don’t need a result object, pass `false`.  
`parameters` - Optional parameters object to be passed to the specified method.

**Description**  
Method; invokes a command or method on the server. You must create a server-side function to define this method.

**Example**  
The following function checks for a message, sends it, then clears the local string.

`- (void)mySend {`  
  `Af2Message *msg = [[Af2Message alloc] init]];`  
  `[msg setName:@"affluxis"];`  
  `[connection call:@"message" result:NO, parameters:msg);`  
  `msg setName:@ = '';`  
`}`
