**Usage**  
`[myRemoteSharedObject connect:netConnection]`

**Parameters**  
`netConnection` - A connected Af2NetConnection object.

**Description**  
Method; connects to a remote shared object on the server through the specified connection. Use this method after issuing `[Af2SharedObject get]`. After a successful connection, the `[Af2SharedObject onSync]` event handler is invoked.

**Example**  
The following example connects to a shared object and initializes it.

`- (void)getMaster {`  
  `NSLog(@"%@%@", @"getMaster called"];`  
  `master = [Af2SharedObject get:@"master" pesistence:YES);`  
  `[master setDelegate:self];`  
  `[master connect:con];`  
`}`  
`- (void)onSync:(Af2Sync *)info {`  
  `NSDictionary *dct = [master data][currentPlaylist];`  
  `NSString *name = [dct objectForKey:@"name"];`  
  `NSLog(@"%@%@", @"SO: ", name);`  
`}`

**See also**  
[[Af2NetConnection (object)]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection-(object)), [[Af2SharedObject get]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject.get), [[Af2SharedObject onSync]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject.onSync)
