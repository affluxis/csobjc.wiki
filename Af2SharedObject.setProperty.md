**Usage**  
`[sharedInfo setProperty:name value:value];`

**Parameters**  
`name` - The name of the property in the shared object.  
`value` - An Objective-C object associated with the property, or `nil` to delete the property.

**Description**  
Method; updates the value of a property in a shared object. If you call `[Af2SharedObject setProperty]` on the server side, it invokes a change message in the `[Af2SharedObject onSync]` method on the client side for any client that is using the shared object. The `name` parameter on the server side is the same as an attribute of the `data` property on the client side when retrieving data.

**Example**  
This example uses the `[Af2SharedObject setProperty]` method to create the property `city` with the value `San Francisco`.

`Param *param = [[Param alloc] init];`  
`[param setName:@"San Francisco"];`  
`myInfo = [Af2SharedObject get:@"foo"];`  
`[myInfo setProperty:@"city" value:param];`  
