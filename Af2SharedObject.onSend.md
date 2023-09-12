**Usage**  
`- (void)onSend:(Af2Send *)infoObject {`  
  `// Your code here`  
`}`

**Parameters**  
`infoObject` - A parameter defined according to the result.

**Description**  
Event handler; invoked when a remote shared object invokes the `send` command.

**Example**  
The following example writes data about the result of a `[Af2SharedObject send]` command.

`- (void)onSend:(Af2Send *)info {`  
  `NSLog(@"%@", info.method);`  
  `NSLog(@"%@", info.parameters);`  
`}`

**See also**  
[[Af2SharedObject send]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject.send)
