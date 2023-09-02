**Usage**  
`[mystream publish:whatToPublish | no]`  

**Parameters**  
`whatToPublish` - A string that identifies the stream. If you pass `@"no"` or an empty string, the publish operation stops. Subscribers to this stream must pass this same name when they call `[Af2NetStream play]`.  

**Description**  
Method; sends streaming audio/video from the client to the server. This method is available only to the publisher of the specified stream. You don’t use this command when you want to let a subscriber play a stream that has already been published. For example, assume you have recorded a stream named "allAboutMe." To enable someone to play it back, you need only open a stream for the subscriber to use:

`publishStream = [[Af2NetStream alloc] init:someConnection];`  
`subscribeStream = [[Af2NetStream alloc] init:someConnection];`  
`[subscribeStream play:@"allAboutMe"];`

This method can invoke `[Af2NetStream onStatus]` with a number of different information objects. For example, if someone is already publishing on a stream with the specified name, `[Af2NetStream onStatus]` is called with a code property of `Af2NetStream.Publish.BadName`.

**Example**  
The following example shows how to publish and then play back a stream.

`connection = [[Af2NetConnection alloc] init];`  
`[connection connect:@"subdomain.domain.com/appName/appInstance"];`  
`srcStream = [[Af2NetStream alloc] init:connection];`  
`[srcStream publish"@"stephen"];`  
`[srcStream attachVideo:[Af2Camera get]];`  
  
`// To stop publishing and recording`  
`[srcStream publish:@"no"];`  
  
`// To play the recorded stream`  
`[srcStream play:@"stephen"];`

**See also**  
[[Af2NetConnection connect]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetConnection.connect), [[Af2NetStream play]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.play), [[Af2NetStream getRenderer]](https://github.com/affluxis/af2_cscobjc/wiki/Af2NetStream.getRenderer)
