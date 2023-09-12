**Usage**  
`[myRemoteSharedObject data]`  

**Description**  
Read-only property; the collection of attributes assigned to the `data` property of the object; these attributes can be shared and/or stored. Each attribute can be an object of any of the basic Objective-C types — Array, Number, Boolean, and so on. For example, the following lines assign values to various aspects of a shared object:

`itemsArray = @[@101, @346, @483];`  
`currentUserIsAdmin = YES;`  
`currentUserName = [@"Ramona"];`  
`[so setProperty:@"itemNumbers" value:itemsArray];`  
`[so setProperty:@"adminPrivileges" value:currentUserIsAdmin];`  
`[so setProperty:@"userName" value:currentUserName];`

All attributes of a shared object’s `data` property are available to all clients connected to the shared object, and all of them are saved if the object is persistent. If you assign `nil` to the attribute of a remote shared object, the server deletes the attribute, and `[Af2SharedObject onSync]` is invoked with a code property of `delete`.

**Example**  
The following example sets the current stream to the user’s selection.

`NSDictionary *dct = [so data][@"msgList"];`  
`curStream = [dct objectForKey:@"viewers"];`

**See also**  
[[Af2SharedObject onSync]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject.onSync), [[Af2SharedObject setProperty]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject.setProperty)
