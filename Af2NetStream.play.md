**Usage**  
`[mystream play:whatToPlay | no]`  

**Parameters**  
`whatToPlay` - An identifying name for live data published by `[Af2NetStream publish]` or `@"no"`. If you pass `@"no"`, the stream stops playing and any additional parameters you send are ignored.

**Description**  
Method; feeds streaming audio and video being published on the server to the client. This method is available only to clients subscribed to the specified stream, not to the stream’s publisher. To view video data, you must call a `[Af2NetStream getRenderer]` method; audio being streamed with the video will be played automatically. This method can invoke `[Af2NetStream onStatus]` with a number of different information objects. For example, if the specified stream isn’t found, `[Af2NetStream onStatus]` is called with a code property of `Af2NetStream.Play.StreamNotFound`.

**Example**  
The following examples show some ways to use this method to play back live streams.

`myConnection = [[Af2NetConnection alloc] init];`  
`[myConnection connect:@"subdomain.domain.com/appName/appInstance"];`  
`dstStream = [[Af2NetStream alloc] init:myConnection];`  
`rndr = [dstStream getRenderer];`  
`// To play a live stream named 'stephen' being published elsewhere`  
`[dstStream play:@"stephen"];`

**See also**  
[[Af2NetStream close]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.close), [[Af2NetStream publish]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.publish)
