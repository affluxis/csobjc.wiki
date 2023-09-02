**Usage**  
`mystream.publish(whatToPublish | false[, opts])`  

**Parameters**  
`whatToPublish` - A string that identifies the stream. If you pass `false` or an empty string, the publish operation stops. Subscribers to this stream must pass this same name when they call `Af2NetStream.play`.  
`opts` - An optional object specifier for screen publishing. The following screen properties are supported `{ fps: 60, height: 768, width: 1024 }`. Default values are `{ fps: 30, height: 1080, width: 1920 }`.

**Description**  
Method; sends streaming audio/video/screen from the client to the server. This method is available only to the publisher of the specified stream. You don’t use this command when you want to let a subscriber play a stream that has already been published. For example, assume you have recorded a stream named 'allAboutMe.' To enable someone to play it back, you need only open a stream for the subscriber to use:

`publishStream = new Af2NetStream(someConnection);`  
`subscribeStream = new Af2NetStream(someConnection);`  
`subscribeStream.play('allAboutMe');`

This method can invoke `Af2NetStream.onStatus` with a number of different information objects. For example, if someone is already publishing on a stream with the specified name, `Af2NetStream.onStatus` is called with a code property of `Af2NetStream.Publish.BadName`.

**Example**  
The following example shows how to publish and then play back a stream.

`connection = new Af2NetConnection();`  
`connection.connect('subdomain.domain.com/appName/appInstance');`  
`srcStream = new Af2NetStream(connection);`  
`srcStream.publish('stephen');`  
`srcStream.attachVideo(Af2Camera.get());`  
  
`// To stop publishing and recording`  
`srcStream.publish(false);`  
  
`// To play the recorded stream`  
`srcStream.play('stephen');`

**See also**  
[Af2NetConnection.connect](https://github.com/affluxis/af2_cscjs/wiki/Af2NetConnection.connect), [Af2NetStream.play](https://github.com/affluxis/af2_cscjs/wiki/Af2NetStream.play), [Af2NetStream.getRenderer](https://github.com/affluxis/af2_cscjs/wiki/Af2NetStream.getRenderer)
