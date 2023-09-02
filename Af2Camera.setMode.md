**Usage**  
`[activeCamera setMode:width height:height fps:fps]`

**Parameters**  
`width` - The requested capture width, in pixels. The default value is 800.  
`height` - The requested capture height, in pixels. The default value is 600.  
`fps` - The requested rate at which the camera should capture data, in frames per second. The default value is 30.

**Description**  
Method; sets the camera capture mode to the native mode that best meets the specified requirements. If the camera does not have a native mode that matches all the parameters you pass, client runtime selects a capture mode that most closely synthesizes the requested mode. By default, client runtime drops frames as needed to maintain image size. When choosing a native mode, client runtime tries to maintain the requested aspect ratio whenever possible. For example, if you issue the command `[activeCamera setMode:400 height:400 fps:30]`, and the maximum width and height values available on the camera are 320 and 288, client runtime sets both the width and height at 288; by setting these properties to the same value, client runtime maintains the 1:1 aspect ratio you requested.

**Example**  
The following example sets the width, height, and fps based on the user’s input.

`[myCam setMode:640 height:480 fps:30];`

**See also**  
[[Af2Camera fps]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.fps), [[Af2Camera height]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.height), [[Af2Camera width]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.width), [[Af2NetStream attachVideo]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.attachVideo)
