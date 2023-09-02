**Usage**  
`[activeMicrophone setQuality:bandwidth]`

**Parameters**  
`bandwidth` - An integer that specifies the maximum amount of bandwidth the current outgoing microphone can use, in bytes per second. The default value is 125000 KB/s, 1 Mbps.

**Description**  
Method; sets the maximum amount of bandwidth per second of the current outgoing video feed. This method is generally applicable only if you are transmitting microphone feed to the server.

**Example**  
The following examples illustrate how to use this method to control bandwidth.

`// Ensure that no more than 8192 (8K/second) is used to send audio`  
`[activeMic setQuality:8192];`

**See also**  
[[Af2Microphone bandwidth]](https://github.com/affluxis/af2_cscobjc/wiki/Af2Microphone.bandwidth)
