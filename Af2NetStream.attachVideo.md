**Usage**  
`[myStream attachVideo:source]`

**Parameters**  
`source` - The source of the video transmission. Valid values are a Af2Camera object (which starts capturing video) and `nil`.

**Description**  
Method; starts capturing video from the specified source, or stops capturing if source is undefined. This method is available only to the publisher of the specified stream. After attaching the video source, you must call `[Af2NetStream publish]` to actually begin transmitting. Subscribers who want to display the video must call the `[Af2NetStream play]` and `[Af2NetStream getRenderer]` methods to display the video. 

**Example**  
The following function publishes a stream containing the camera output.

`- (void)pubLive {`  
  `// Create a new source stream.`  
  `srcStream = [[Af2NetStream alloc] init:connection];`  
  `// Attach the camera activity to the source stream. This`  
  `// call causes a warning message to show which service is`  
  `// requesting access. It also gives the user the option of`  
  `// not sending the camera activity to the server.`  
  `[srcStream attachVideo:myCam];`  
  `// Get the stream name from the user input.`  
  `mySubj = subject;`  
  `// Assuming the user named the stream ’webCamStream’,`  
  `// publish the live camera activity as 'webCamStream'.`  
  `[srcStream publish:mySubj];`  
`}`

**See also**  
[[Af2Camera:object]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera-(object)), [[Af2Camera setMode]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Camera.setMode), [[Af2NetStream publish]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.publish), [[Af2NetStream getRenderer]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.getRenderer)
