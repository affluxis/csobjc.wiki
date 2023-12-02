**Usage**  
`[ns setMode:width height:height fps:fps]`

**Parameters**  
`width` - The requested playback width, in pixels. The default value is 480.  
`height` - The requested playback height, in pixels. The default value is 640.  
`fps` - The requested rate at which the playback stream should capture data, in frames per second. The default value is 30.

**Description**  
Method; sets the playback stream request mode. If the playback stream does not meet a native mode that matches all the parameters you pass, client runtime selects a playback mode that most closely synthesizes the requested mode. Available only to playback stream. 

**Example**  
The following example sets the width, height, and fps based on the user’s input.

`[myCam setMode:480 height:640 fps:30];`

**See also**  
[[Af2NetStream setQuality]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.setQuality)
