**Usage**  
`so.onSend = function(infoObject) {`  
  `// Your code here`  
`}`

**Parameters**  
`infoObject` - A parameter defined according to the result.

**Description**  
Event handler; invoked when a remote shared object invokes the `send` command.

**Example**  
The following example writes data about the result of a `Af2SharedObject.send` command.

`so.onSend = function(info) {`  
  `log += info.method + '\n';`  
  `log += info.parameters + '\n';`  
`}`

**See also**  
[[Af2SharedObject send]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject.send)
