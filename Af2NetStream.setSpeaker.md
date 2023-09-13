**Usage**  
`[mystream setSpeaker:mode]`  

**Parameters**  
`mode` - A boolean that specifies audio output medium.  

**Description**  
Method; sends playback streaming audio to the device's audio output medium. This method is available only to the player of the specified stream.  

**Example**  
The following example switches audio output to speaker.

`[mystream setSpeaker:YES];`  

**See also**  
[[Af2NetStream play]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.play)