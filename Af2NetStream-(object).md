The Af2NetStream object opens a one-way streaming connection between the client runtime and the server through a connection made available by a Af2NetConnection object. A Af2NetStream object is like a channel inside a Af2NetConnection object; this channel can either publish audio and/or video data, using `[Af2NetStream publish]`, or subscribe to a published stream and receive data, using `[Af2NetStream play]`. You can publish or play live (real-time) data. The following steps summarize the sequence of actions required for publishing real-time audio and video using the server:

1. Use `[[Af2NetConnection alloc] init]` to create a Af2NetConnection object.
2. Use `[Af2NetConnection connect:@"subdomain.domain.com/appName/appInstanceName"]` to connect the application to the server.
3. Use `[[Af2NetStream alloc] init:connection]` to create a data stream over the connection.
4. Use `[Af2NetStream attachAudio:audioSource]` to capture and send audio over the stream, and `[Af2NetStream attachVideo:videoSource]` to capture and send video over the stream.
5. Use `[Af2NetStream publish:publishName]` to give this stream a unique name and send data over the stream to the server, so others can receive it. You can also record the data as you publish it, so that users can play it back later. Client runtimes that subscribe to this stream will use the name specified here; that is, they will call the same `[Af2NetConnection connect]` method as the publisher, and then call a `[Af2NetStream play:publishName]` method. They will also have to call `[Af2NetStream getRenderer]` to display the video.

Multiple streams can be open simultaneously over one connection, but each stream either publishes or plays. To publish and play over a single connection, open two streams over the connection, as shown in the following example. This example publishes audio and video data in real time on one stream and plays it back on another stream on the same client, through the same connection.

`// These lines begin broadcasting`  
`nc = [[Af2NetConnection alloc] init]; // create connection object`  
`[nc connect:@"subdomain.domain.com/App"]; // connect to the server`  
`ns = [[Af2NetStream alloc] init:nc]; // open stream within connection`  
`[ns attachAudio:[Af2Microphone get]]; // capture audio`  
`[ns attachVideo:[Af2Camera get]]; // capture video`  
`[ns publish:@"todays_news"]; // begin broadcasting`  

`// These lines open a stream to play the video portion of the broadcast`  
`// inside a Video object named myVideoArea.`  
`// The audio is played through the standard output device - you don't`  
`// need to issue a separate command to hear the audio.`  
`ns2 = [[Af2NetStream alloc] init:nc]; // open another stream over the same connectionn`  
`rndr = [ns2 getRenderer]; // get playback video feed`  
`[ns2 play:@"todays_news"]; // play uses the same name as publish, above`  

In the previous example, note that the publisher calls an `attachVideo` method. The publisher calls `[Af2NetStream attachVideo]` to connect a video feed to a stream. The subscriber calls `[Af2NetStream getRenderer]` to get playback video feed; the incoming video is displayed inside this object. Note also that although the publisher calls an `attachAudio` method, the subscriber does not. This is because audio sent through a stream is played through the subscriber’s standard audio output device by default; the subscriber doesn’t have to attach the incoming audio to an object.
