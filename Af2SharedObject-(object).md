Shared objects are quite powerful: they offer real-time data sharing between multiple client runtimes and objects that are persistent on the remote location. You can think of remote shared objects as real-time data transfer devices. Common ways to use shared objects are summarized below.

* Storing and sharing data on a server

A shared object can store data on the server for other clients to retrieve. For example, you can open a remote shared object, such as a phone list, that is persistent on the server. Whenever a client makes any changes to the shared object, the revised data is available to all clients that are currently connected to the object or who later connects to it.

* Sharing data in real time

A shared object can share data among multiple clients in real time. For example, you can open a remote shared object that stores real-time data, such as a list of users connected to a chat room, that is visible to all clients connected to the object. When a user enters or leaves the chat room, the object is updated and all clients that are connected to the object see the revised list of chat room users.

The following examples show a few ways shared objects are called within client programs. Note that in order to create a remote shared object, you must first connect to the server.

`// Create a remote shared object that is not persistent on the server`  
`nc = [[Af2NetConnection alloc] init];`  
`[nc connect:@"sudomain.domain.com/chat/room3"];`  
`so = [Af2SharedObject get:@"users"];`  
`[so connect:nc];`  
  
`// Create a remote shared object that is persistent on the server`  
`nc = [[Af2NetConnection alloc] init];`  
`[nc connect:@"subdomain.domain.com/chat/room3"];`  
`so = [Af2SharedObject get:@"users" persistence:YES);`  
`[so connect:nc];`
