**Usage**  
`[activeCamera updateFrame:rect]`

**Parameters**  
`rect` - A CGRect value to position the frame of the camera horizontally and vertically.  

**Description**  
Method; sets the local camera frame position in the view that best meets the specified requirements. 

**Example**  
The following example positions the camera frame.  

`[myCam updateFrame:CGRectMake(0, 10, 240, 320)];`

**See also**  
[[Af2Camera height]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.height), [[Af2Camera width]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.width) 