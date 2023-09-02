**Usage**  
`[[Af2NetConnection alloc] init]`

**Returns**  
A Af2NetConnection object.

**Description**  
Constructor; creates an object that can be used to connect to the server. After creating the Af2NetConnection object, use `[Af2NetConnection connect]` to make the actual connection.

**Example**  
The following `[self doConnect]` function uses the Af2NetConnection constructor to create a new connection and connect to the server.

`- (void)doConnect {`  
  `// Make a new connection object`  
  `connection = [[Af2NetConnection alloc] init];`  
  `// Get the name of the server from user input`  
  `// and assign it to a variable named myURL`  
  `myURL = serverName;`  
  `// Connect to the service`  
  `NSString *str = [NSString stringWithFormat:@"%@%@", myURL, @"/someApp/someInstance"];`  
  `[connection connect:str];`  
`}`

**See also**  
[[Af2NetConnection connect]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.connect)
