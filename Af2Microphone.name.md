**Usage**  
`[activeMicrophone name]`

**Description**  
Read-only property; a string that specifies the name of the current sound capture device, as returned by the sound capture hardware.

**Example**  
The following example displays the name of the default microphone in the Console window.

`myMic = [Af2Microphone get];`  
`NSLog(@"%@%@" @"The microphone name is: ", [myMic name]);`

**See also**  
[[Af2Microphone get]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Microphone.get), [[Af2Microphone names]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Microphone.names)
