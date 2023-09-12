**Usage**  
`sharedInfo.setProperty(name, value);`

**Parameters**  
`name` - The name of the property in the shared object.  
`value` - A JavaScript object associated with the property, or `undefined` to delete the property.

**Description**  
Method; updates the value of a property in a shared object. If you call `Af2SharedObject.setProperty` on the server side, it invokes a change message in the `Af2SharedObject.onSync` method on the client side for any client that is using the shared object. The `name` parameter on the server side is the same as an attribute of the `data` property on the client side when retrieving data.

**Example**  
This example uses the `Af2SharedObject.setProperty` method to create the property `city` with the value `San Francisco`. It then enumerates all the property values in a for loop and prints out the results by using a `trace` action.

`myInfo = Af2SharedObject.get('foo');`  
`var addr = myInfo.getProperty('address');`  
`myInfo.setProperty('city', { name: 'San Francisco' });`  
`var names = sharedInfo.getPropertyNames();`  
`for (x in names) {`  
  `trace("Value of property " + x + " = " + names[x]);`  
`}`

**See also**  
[[Af2SharedObject getProperty]](https://github.com/affluxis/af2_cscobjc/wiki/Af2SharedObject.data)
