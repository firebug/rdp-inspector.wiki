This page serves as a central place for collecting information about required WebSocket platform API. The goal is extending RDP inspector to track also WebSocket connections and data sent over it.

### Requirements
* Get list of existing WS connections (we need to filter per tab)
* Track opening and closing of WS connections (we need to filter per tab)
* Intercept all sent/received frames for specific connection
* Access full frame data (both frame meta data as well as the payload)

Questions:
* Why tracking messages isn't enough?

### Bugzilla
List of existing bugzilla reports

* [Bug 885508](https://bugzilla.mozilla.org/show_bug.cgi?id=885508) - Allow developers to inspect websocket connections
  * Patch monkey patching WebSocket JS API availble, but it's dead end, platform API needed
  * [Comment #28](https://bugzilla.mozilla.org/show_bug.cgi?id=885508#c28), great WS background introduction
* [Bug 927481](https://bugzilla.mozilla.org/show_bug.cgi?id=927481) - observe in-content WebSocket frames
  * Request to observer WS frames. Observing messages doesn't seem to be enough (a message can span more frames).
* [Bug 977858](https://bugzilla.mozilla.org/show_bug.cgi?id=977858) - Should be able to attach an nsiWebSocketListener to a web socket that's already open
  * Suggested API: <existing-ws-connection>.SetObserver(nsIWebsocketListener, nsIEventTarget);
  * [Comment #3](https://bugzilla.mozilla.org/show_bug.cgi?id=977858#c3) suggests that only a single observer will be supported. No way, there can be more extensions observing the WS connections.
* [Bug 720176](https://bugzilla.mozilla.org/show_bug.cgi?id=720176) - WebConsole should be able to log WebSocket messages
* [Bug 765651](https://bugzilla.mozilla.org/show_bug.cgi?id=765651) - WebSocket connections are listed with the "http:" protocol in the console.

### Articles
* [Inspecting WebSocket Traffic with Chrome Developer Tools](http://blog.kaazing.com/2012/05/09/inspecting-websocket-traffic-with-chrome-developer-tools/)

### Further Resources
* https://etherpad.mozilla.org/extending-devtools

