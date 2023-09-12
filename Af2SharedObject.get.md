**Usage**  
`[Af2SharedObject get:objectName[, persistence]]`  

**Parameters**  
`objectName` - The name of the object. Spaces are not allowed in a shared object name.  
`persistence` - An optional value that specifies whether the attributes of the shared object’s data property are persistent remotely. A value of `YES` specifies that the shared object is persistent on the server.

**Returns**  
A reference to an object that can be shared across multiple clients.

**Description**  
Method; returns a reference to an object that can be shared across multiple clients by means of the server. After issuing this command, use `[Af2SharedObject connect]` to connect the object to the server, as shown below.

`con = [[Af2NetConnection alloc] init];`  
`[con connect:@"subdomain.domain.com/applicationName"];`  
`myObject = [Af2SharedObject get:@"mo" persistence:YES);`  
`[myObject connect:con];`

To confirm that the local and remote copies of the shared object are in sync, use the `[Af2SharedObject onSync]` event handler. All clients that want to share this object must pass the same values for `objectName`. By default, the shared object is not persistent on the server; that is, when all clients close their connections to the shared object, it is deleted. To create a shared object that is saved locally or on the server, pass a value for `persistence`. Remote shared objects that are not persistent on the server are created in a different namespace from remote shared objects that are persistent on the server.

**Example**  
The following example illustrates the sequence of steps required to create a nonpersistent remote shared object.

`// open connection to server`  
`nc = [[Af2NetConnection alloc] init];`  
`[nc connect:@"subdomain.domain.com/someApp"];`  
`mySO = [Af2SharedObject get:@"myObject"];`  
`[mySO connect:nc];`

**See also**  
[[Af2NetConnection (object)]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection-(object)), [[Af2SharedObject (object)]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject-(object)), [[Af2SharedObject connect]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject.connect), [[Af2SharedObject onSync]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject.onSync)
