**Usage**  
`[activeCamera updateFrame:rect]`

**Parameters**  
`rect` - A SGRect value to position the frame of the camera horizontally and vertically.  

**Description**  
Method; sets the camera frame position in the view capture that best meets the specified requirements. 

**Example**  
The following example positions the camera frame. 
`[myCam updateFrame:SGRectMake(0, 10, 240, 320)];`

**See also**  
[[Af2Camera height]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.height), [[Af2Camera width]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.width) 