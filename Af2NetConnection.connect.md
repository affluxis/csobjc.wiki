Usage
myConnection.connect(targetURI, [, p1 ... pN])
Parameters
targetURI The Uniform Resource Identifier (URI) of the application on the Flash
Communication Server that should run when the connection is made. To specify targetURI, use
one of the following formats (items in brackets are optional):
• rtmp:[port]/appName[/instanceName] (acceptable if the movie and the Flash
Communication Server are on the same machine)
• rtmp://host[:port]/appName[/instanceName]

For example, the following URIs are formatted correctly:
• rtmp://www.myCompany.com/myMainDirectory/groupChatApp/HelpDesk
• rtmp:/sharedWhiteboardApp/June2002
p1 ... pN Optional parameters of any type to be passed to the application specified in
targetURI. If the application is unable to process the parameters in the order in which they are
received, NetConnection.onStatus is invoked with the code property set to
NetConnection.Connect.Rejected.
Returns
A Boolean value of true if you passed in a valid URI, false otherwise. (To determine if the
connection was successfully completed, use NetConnection.onStatus.).
Description
Method; connects to an application on the Flash Communication Server. This method can also
be used to communicate with an application server. For information, see Using Flash Remoting.
If you want to use this connection for publishing or playing audio or video in real time, or to
publish or play previously recorded audio or video streams, you must connect to the Flash
Communication Server and then create a NetStream object within this NetConnection object.
For more information, see the “NetStream (object)” entry.
If you want to use this connection for synchronizing data among multiple clients or between the
client and a server, you must connect to the Flash Communication Server and then create a
remote shared object within this NetConnection object. For more information, see the
“SharedObject (object)” entry.
When you call this method, the NetConnection.onStatus event handler is invoked with an
information object that specifies whether the connection succeeded or failed. For more
information, see the example below and NetConnection.onStatus. If the connection is
successful, NetConnection.isConnected is set to true.
Because of network and thread timing issues, it is better to place a NetConnection.onStatus
handler in a script before a NetConnection.connect method. Otherwise, the connection might
complete before the script executes the onStatus handler initialization. Also, all security checks
are made within the connect method, and notifications will be lost if the onStatus handler is
not yet set up.
If the specified connection is already open when you call this method, an implicit
NetConnection.close method is invoked, and then the connection is reopened.
During the connection process, any server responses to subsequent NetConnection.call,
NetStream.send, or SharedObject.send methods are queued until the server authenticates the
connection and NetConnection.onStatus is invoked. The call or send methods are then
processed in the order received. Any pending updates to remote shared objects are also queued
until the connection is successful, at which point they are transmitted to the server.
Video and audio, however, are not queued during the connection process. Any video or audio
that is streaming from the server is ignored until the connection is successfully completed. For
example, confirm that the connection was successful before enabling a button that calls the
NetStream.publish method.

If your connection fails, make sure you have met all the requirements for connecting successfully:
• You are specifying the correct protocol name for connecting to the server (rtmp for the Flash
Communication Server).
• You are connecting to a valid application on the correct server.
• You have a subdirectory in the FlashCom application directory with the same name as the
application.
• The server is running.
To distinguish among different instances of a single application, pass a value for instanceName as
part of targetURI. For example, you may want to give different groups of people access to the
same application without having them interact with each other. To do so, you can open multiple
chat rooms at the same time, as shown below.
nc.connect("rtmp://www.myserver.com/chatApp/peopleWhoSew")
nc.connect("rtmp://www.myserver.com/chatApp/peopleWhoKnit")
In another case, you may have an application named “lectureSeries” that records and plays back
classroom lectures. To save individual lectures, pass a different value for instanceName each time
you record a lecture, as shown below.
// Record Monday’s lecture
nc.connect("rtmp://www.myserver.com/lectureSeries/Monday");
...
ns.connect(nc);
ns.publish("lecture", "record");
// Record Tuesday’s lecture
nc.connect("rtmp://www.myserver.com/lectureSeries/Tuesday");
...
ns.connect(nc);
ns.publish("lecture", "record");
// and so on
// Play back one of the lectures
nc.connect("rtmp://www.myserver.com/lectureSeries/Monday");
...
ns.connect(nc);
ns.play("lecture")
You can also nest instance names, as shown below.
nc.connect("rtmp://www.myserver.com/chatApp/peopleWhoSew/Monday")
nc.connect("rtmp://www.myserver.com/chatApp/peopleWhoSew/Tuesday")
For information on where recorded streams are stored on the server, see NetStream.publish.

Understanding file naming and domains used with this method
If an HTML page containing a movie is accessed differently (with regards to domain names) from
the way the movie itself accesses the Flash Communication Server, then the connection will not
be successful. This is a security feature of the Flash Player. But in some cases, this may be
inconvenient.
For example, if a web page containing a movie is served on an intranet from, say, http://
deptserver.mycorp.com, it can also be accessed simply by http://deptserver. If the page is accessed
via, say, http://deptServer/tcpage.htm, but the movie specifies deptServer.mycorp.com in the
targetURI, then the movie will not make a successful connection to the server. Similarly, if the
web page and movie are accessed as http://deptserver.mycorp.com/tcpage.htm, but the movie
specifies rtmp://deptserver in the targetURI, it will not connect.
There are a few things you can do to prevent the security policies from inconveniencing you or
your users. First, and easiest, is to use a targetURI that doesn’t specify a server name. (This is
applicable only if the Flash Communication Server and web server are running on the same
machine.) To do so, leave off the second slash in the targetURI. For example, the following
commands will make the Flash Player attempt to connect to the same host and domain as the web
server the SWF file was served from.
nc = new NetConnection();
nc.connect("rtmp:/myApp");
Second, there is a bit of JavaScript you can use in your HTML page to avoid the security
problem. Assuming the movie uses a fully qualified domain name URL to access the Flash
Communication Server, this JavaScript redirects the web page to an explicitly named full
URL, like this:
<SCRIPT language="javascript">
//if the URL didn’t have the domain on it
if (document.URL.indexOf("mycorp.com") == -1) {
//redirect to a version that does
document.URL="http://deptServer.mycorp.com/tcpage.htm";
}
</script>
Finally, if you own a domain name, have access to the DNS records of that domain name, and
have a static IP address for your Flash Communication Server, you can create address ("A")
records to point a host name to that IP address. For instance, flashcom.mycorp.com could map to
the machine running the Flash Communication Server and having an IP address provided by
your IT department or ISP. Your web pages can continue to be hosted by whatever means you are
currently using. ("CNAME" records are recommended if you need to forward traffic to a server
that has a DNS-accessible host name but may or may not have a static IP address.)
Example
The following example connects to the funAndGames application on the macromedia server.
con = new NetConnection();
con.connect("rtmp://real.macromedia.com/funAndGames");
See also
NetConnection.close, NetConnection.onStatus
