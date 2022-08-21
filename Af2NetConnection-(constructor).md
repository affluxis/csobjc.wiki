**Usage**  
`[Af2NetConnection alloc]`

**Parameters**  
None.

**Returns**  
A Af2NetConnection object.

**Description**  
Constructor; creates an object that can be used to connect iOS/iPadOs runtime to the communication server. After creating the Af2NetConnection object, use `Af2NetConnection.connect` to make the actual connection.

**Example**  
The following `[doConnect]` function uses the Af2NetConnection constructor to create a new connection and connect to the server.

`function doConnect() {`  
 `// Make a new connection object`  
 `connection = [[Af2NetConnection alloc] init];`  
 `// Connect to the service`  
 `[connection connect@"wss://domain.com:8443/someApp/someInstance" vhost:@"vhost"];`  
`}`

**See also**  
NetConnection.connect