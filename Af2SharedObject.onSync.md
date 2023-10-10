**Usage**  
`- (void)onSync:(Af2Sync *)list {`  
  `// Your code here`  
`};`

**Parameters**  
`list` - An array of objects that contain information about the properties of a shared object that have changed since the last time the `onSync` method was called. The following lists the codes and meanings for the properties.

`success` - A server change of the shared object was accepted.  
`change` - A property was changed by another subscriber.  
`delete` - A property was deleted. This notification can occur when a server deletes a shared object or if another subscriber deletes a property.  
`clear` - All the properties of a shared object are deleted. In this case, the `name` property contains the name of the Af2SharedObject.  
`name` - The name of a property that has changed or been deleted.  
`oldValue` - The old value of the property. This is only valid for the change and delete codes.

**Description**  
Event handler; invoked when a shared object changes. You should set this method to point to a function you define in order to receive notification of changes made by other subscribers for shared objects owned by the application instance.

**Example**  
The following example creates a function that is invoked whenever a property of the shared object so changes:

`so = [Af2SharedObject get:@"MasterUserList" persistence:YES];`  
`// the list parameter is an array of objects containing information`  
`// about successfully changed properties`  
`// from the last time onSync() was called`  
`- (void)onSync:(Af2Sync *)list {`  
  `if ([[list code] isEqualToString:@"success"]) {`  
    `// deal with the "success" case`  
  `} else if ([[list code] isEqualToString:@"change"]) {`  
    `// deal with the "change" case`  
  `} else if ([[list code] isEqualToString:@"delete"]) {`  
    `// deal with the "delete" case`  
  `} else if ([[list code] isEqualToString:@"clear"]) {`  
    `// deal with the "clear" case`  
  `}`  
`}`  

**See also**  
[Af2SharedObject.data](https://github.com/affluxis/af2_cscjs/wiki/Af2SharedObject.data)
