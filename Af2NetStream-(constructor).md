**Usage**  
`[[Af2NetStream alloc] init:netConnection]`

**Parameters**  
`netConnection` - A Af2NetConnection object to communicate with the server.

**Returns**  
A Af2NetStream object.

**Description**  
Constructor; creates a stream that can be used for publishing (sending) or playing (receiving) data through the specified server connection. You can’t publish and play data over the same stream at the same time. For example, if you are publishing on a stream and then call `[Af2NetStream play]`, an implicit `[Af2NetStream close]` method is called; the publishing stream then becomes a subscribing stream. However, you can create multiple streams that run simultaneously over the same connection: one stream publishes and another stream plays.

**Example**  
The following example shows how a publishing client and a subscribing client can connect to the server and then open an application stream for sending (publishing) or receiving (playing) data over this connection.

`// Publishing client contains this code.`  
`connection = [[Af2NetConnection alloc] init]; // create Af2NetConnection object`  
`[connection connect:@"subdomain.domain.com/app"]; // connect to the server`  
`myStream = [[Af2NetStream alloc] init:connection]; // open app stream within connection`  
`[myStream publish:@"myWeddingVideo"]; // publish data over this stream`  

`// Subscribing client contains this code.`  
`// Note that the connection and stream names are the same as those`  
`// used by the publishing client. This is neither required nor prohibited,`  
`// because the scripts are running on different machines.`  
`// However, the parameters used with connect() and play() below`  
`// must be the same as those used with connect() and publish() above.`  
`connection = [[Af2NetConnection alloc] init];`  
`[connection connect:@"subdomain.domain.com/app"];`  
`myStream = [[Af2NetStream alloc] init:connection];`  
`[myStream play:@"myWeddingVideo"];`

**See also**  
[[Af2NetConnection:object]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection-(object)), [[Af2NetStream attachAudio]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.attachAudio), [[Af2NetStream attachVideo]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.attachVideo), [[Af2NetStream play]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.play), [[Af2NetStream publish]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.publish), [[Af2NetStream getRenderer]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.getRenderer)
