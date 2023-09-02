**Usage**  
`- (NSObject *)onResult:(Af2Result *)info {`   
  `// Your code here`  
  `return nil;`  
`}`

**Parameters**  
`info` - A parameter defined according to the result.

**Description**  
Event handler; invoked when a server responds with a message.

**Example**  
The following example writes data about the result of a server-to-client (return) call.

`- (NSObject *)onResult:(Af2Result *)info {`  
  `NSLog(@"%@", @"Application status.");`  
  `NSLog(@"%@%@", @"Method: ", [info method]);`  
  `NSLog(@"%@%@", @"Application: ", [info application]);`  
  `return nil;`  
`}`

**See also**  
[[Af2NetConnection call]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.call), [[Af2NetConnection close]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.close), [[Af2NetConnection connect]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.connect), [[Af2NetConnection onStatus]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.onStatus)
