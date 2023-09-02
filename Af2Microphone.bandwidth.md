**Usage**  
`[activeMicrophone bandwidth]`

**Description**  
Read-only property; an integer that specifies the maximum amount of bandwidth the current outgoing microphone can use, in bytes. To set this property, use `[Af2Microphone setQuality]`.

**Example**  
The following example displays microphone's bandwidth.

`NSLog(@"%@%lu", @"Microphone bandwidth: ", [myMic bandwidth]);`

**See also**  
[[Af2Microphone setQuality]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Microphone.setQuality)
