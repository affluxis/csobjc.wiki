**Usage**  
`[myConnection connect:targetURI vhost:vhost [parameters:pN]]`

**Parameters**  
`targetURI` - The Uniform Resource Identifier (URI) of the application on the communication server that should run when the connection is made. Use the following format (items in brackets are optional): `wss://host:port/appName[/instanceName]`. For example, the following URI is formatted correctly: wss://myCompany.com:8443/myMainDirectory/groupChatApp/HelpDesk.  
`vhost` - a namespace to direct your communication applications to.  
`parameters` - An optional parameter of `NSObject` type to be passed to the application specified in `targetURI`.

**Returns**  
A Boolean value of `true` if you passed in a valid URI, `false` otherwise. (To determine if the connection was successfully completed, use `AfNetConnection.onStatus`.).

**Description**  
Method; connects to an application on the communication server. If you want to use this connection for publishing or playing audio or video in real time, or to publish or play previously recorded audio or video streams, you must connect to the communication server and then create a `Af2NetStream` object within this `Af2NetConnection` object. For more information, see the “[Af2NetStream (object)](https://github.com/affluxis/af2_cscobjd/wiki/Af2NetStream-(object))” entry. If you want to use this connection for synchronizing data among multiple clients or between the client and a server, you must connect to the communication server and then create a remote shared object within this `Af2NetConnection` object. For more information, see the “[Af2SharedObject (object)](https://github.com/affluxis/af2_cscobjd/wiki/Af2SharedObject-(object))” entry. When you call this method, the `Af2NetConnection.onStatus` event handler is invoked with an information object that specifies whether the connection succeeded or failed. For more information, see the example below and `Af2NetConnection.onStatus`. If the connection is successful, `Af2NetConnection.isConnected` is set to `true`. Because of network and thread timing issues, it is better to place a `Af2NetConnection.onStatus` handler in a script before a `Af2NetConnection.connect` method. Otherwise, the connection might complete before the script executes the `onStatus` handler initialization. Also, all security checks
are made within the connect method, and notifications will be lost if the `onStatus` handler is not yet set up. If the specified connection is already open when you call this method, an implicit `Af2NetConnection.close` method is invoked, and then the connection is reopened. During the connection process, any server responses to subsequent `Af2NetConnection.call`, `Af2NetStream.send`, or `Af2SharedObject.send` methods are queued until the server authenticates the connection and `Af2NetConnection.onStatus` is invoked. The `call` or `send` methods are then processed in the order received. Any pending updates to remote shared objects are also queued until the connection is successful, at which point they are transmitted to the server. Video and audio, however, are not queued during the connection process. Any video or audio that is streaming from the server is ignored until the connection is successfully completed. For example, confirm that the connection was successful before enabling a button that calls the `Af2NetStream.publish` method. If your connection fails, make sure you have met all the requirements for connecting successfully:

* You are specifying the correct protocol name for connecting to the server (wss for the communication server).
* You are connecting to a valid application on the correct server.
* You have a subdirectory in the applications directory with the same name as the application.
* The server is running.

To distinguish among different instances of a single application, pass a value for `instanceName` as part of `targetURI`. For example, you may want to give different groups of people access to the same application without having them interact with each other. To do so, you can open multiple chat rooms at the same time, as shown below.

`[nc connect:@"wss://myserver.com:8443/chatApp/peopleWhoSew" vhost:@"vhost"];`  
`[nc connect:@"wss://myserver.com:8443/chatApp/peopleWhoKnit" vhost:@"vhost"];`

In another case, you may have an application named “lectureSeries” that records and plays back classroom lectures. To save individual lectures, pass a different value for `instanceName` each time you record a lecture, as shown below.

`// Record Monday’s lecture`  
`[nc connect@"wss://myserver.com:8443/lectureSeries/Monday" vhost:@"vhost");`  
`...`  
`[ns connect:nc];`  
`[ns publish:@"lecture" mode:@"record"];`  
`// Record Tuesday’s lecture`  
`[nc connect:@"wss://myserver.com:8444/lectureSeries/Tuesday" vhost:@"vhost"];`  
`...`  
`[ns connect:nc];`  
`[ns publish:@"lecture" mode:@"record"];`  
`// and so on`  
`// Play back one of the lectures`  
`[nc connect:@"wss://myserver.com:8443/lectureSeries/Monday" vhost:@"vhost"];`  
`...`  
`[ns connect:nc];`  
`[ns play:@"lecture"];`  
`You can also nest instance names, as shown below.`  
`[nc connect:@"rtmp://www.myserver.com/chatApp/peopleWhoSew/Monday" vhost:@"vhost"];`  
`[nc connect:@"rtmp://www.myserver.com/chatApp/peopleWhoSew/Tuesday" vhost:@"vhost"];`  

For information on where recorded streams are stored on the server, see [Af2NetStream.publish](https://github.com/affluxis/af2_cscobjd/wiki/Af2NetStream.publish).

**Example**  
The following example connects to the `funAndGames` application on the Affluxis server.

`con = [[Af2NetConnection alloc] init];`  
`[con connect:@"rtmp://real.macromedia.com/funAndGames" vhost:@"vhost");`

**See also**
[Af2NetConnection.close](https://github.com/affluxis/af2_cscobjd/wiki/Af2NetConnection.close), [Af2NetConnection.onStatus](https://github.com/affluxis/af2_cscobjd/wiki/Af2NetConnection.onStatus)
