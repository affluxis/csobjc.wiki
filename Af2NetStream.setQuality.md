**Usage**  
`[ns setQuality:cameraBandwidth microphoneBandwidth:microphoneBandwidth]`

**Parameters**  
`cameraBandwidth` - An integer that specifies the maximum amount of bandwidth the current incoming video feed can use, in bytes per second. The default value is 125000 KB/s, 1 Mbps.   
`microphoneBandwidth` - An integer that specifies the maximum amount of bandwidth the current incoming audio feed can use, in bytes per second. The default value is 125000 KB/s, 1 Mbps. 

**Description**  
Method; sets the maximum amount of bandwidth per second or the required audio/video quality of the current incoming media feed. This method is generally applicable only if you are playing back audio/video from the server.

**Example**  
The following examples illustrate how to use this method to control bandwidth.

`// Ensure that no more than 8192 (8K/second) is used to playback audio/video`  
`[ns setQuality:8192 microphoneBandwidth:8192];`

**See also**  
[[Af2NetStream setMode]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.setMode)
