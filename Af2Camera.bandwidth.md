**Usage**  
`[activeCamera bandwidth]`

**Description**  
Read-only property; an integer that specifies the maximum amount of bandwidth the current outgoing video feed can use, in bytes. To set this property, use `[Af2Camera setQuality]`.

**Example**  
The following example displays camera's bandwidth.

`NSLog(@"%@%lu", @"Bandwidth: ", (unsigned long)[myCam bandwidth]);`

**See also**  
[[Af2Camera setQuality]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.setQuality)
