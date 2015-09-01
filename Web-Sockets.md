This page serves as a central place for collecting information about required WebSocket platform API. The goal is extending RDP inspector to track also WebSocket connections and data sent over it.

### Bugzilla
List of existing bugzilla reports

* [Bug 885508](https://bugzilla.mozilla.org/show_bug.cgi?id=885508) - Allow developers to inspect websocket connections
** Patch monkey patching WebSocket JS API availble, but it's dead end, platform API needed
** [Comment #28](https://bugzilla.mozilla.org/show_bug.cgi?id=885508#c28), great WS background introduction
* [Bug 927481](https://bugzilla.mozilla.org/show_bug.cgi?id=927481) - observe in-content WebSocket frames
** Request to observer WS frames. Observing messages doesn't seem to be enough (a message can span more frames).