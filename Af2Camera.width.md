**Usage**  
`[activeCamera width]`

**Description**  
Read-only property; the current capture width, in pixels. To set a desired value for this property, use `[Af2Camera setMode]`.

**Example**  
The following line of code displays the current width value.

`NSLog(@"%@%lu", @"Camera width: ", [myCam width]);`

**See also**  
[[Af2Camera setMode]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.setMode), [[Af2Camera height]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.height)
