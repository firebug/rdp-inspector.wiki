RDP Inspector is a Firefox extension that intercepts [Remote Debugging Protocol](https://developer.mozilla.org/en-US/docs/Tools/Remote_Debugging) (RDP) and shows all data sent and received.

* The minimum required browser version is **Firefox 38**

[Install](https://github.com/firebug/rdp-inspector/releases) latest RDP Inspector (or get from [addons.mozilla.org](https://addons.mozilla.org/cs/firefox/addon/rdp-inspector/))

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/chrome/skin/classic/shared/icon64.png)

# Features
* Displaying RDP Packets
* Packet Details Inspection
* Filtering Displayed Packets
* Get Summary Data
* Search In Packet List
* Sending Test Packet
* Registered Actors Inspection (in-progress)

Are you missing a feature? Create [a report](https://github.com/firebug/rdp-inspector/issues)

## Start with RDP Inspector
You should see a new **RDP Inspector button** at the top-right corner of your browser window after installation (the final icon is under construction).

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/docs/images/start-button.png)

Clicking the button opens RDP Inspector console window.

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/docs/images/inspector-console.png)

## Packet Details Inspection
RDP Inspector shows also all packet properties as an expandable tree. There are two ways how to inspect packet details. Either select a packet in the list and see it in the **Packet Details** side panel or show packet details inline using an existing option.

![](https://github.com/firebug/rdp-inspector/blob/master/docs/images/packet-details.png)

## Filtering Displayed Packets
The list of packets can be easily filtered by typing into a **Search Box** located at the top right corner of the console window.

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/docs/images/packet-filter.png)

The screenshots above shows how to filter the list to see only "listTabs" packets.

## Get Summary Data
RDP Inspector allows to get summary data at any time. Pressing the **Summary** button in the toolbar appends summary separator at the end of the list.

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/docs/images/summary.png)

The screenshot above shows that 72 packets have been sent to the debugger server (total size 19,63 KB) and 95 packets have been received (total size 60,53 KB).

## Search In Packet List
Search in the packet list is also supported. Pressing the **Find** button in the toolbar opens standard browser search bar. See the following screenshot:

![](https://github.com/firebug/rdp-inspector/blob/master/docs/images/search.png)

## Sending Test Packet
This feature allows sending a custom packet to the debugger server. All you need to do is selecting the **Send Packet** side panel create packet properties and press the **Send** button.

In order to create a new packet property click on 'New...' (yellow) line at the top of the panel and type its name.

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/docs/images/send-packet1.png)

As soon as you press the _Enter_ key the property is inserted at the end of the list.

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/docs/images/send-packet2.png)

The default value is set to _undefined_ and you can change it by clicking at the value text. Strings need to be inserted within quotes and new objects (JSON packet sub tree) can be crated by typing `{}` into the value input box.

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/docs/images/send-packet3.png)

When the packet is ready press the *Send* button and check out new packets displayed in the list.

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/docs/images/send-packet4.png)

The screenshot above shows that our test properties has been sent. You can also see the response from the debugger server.

## Registered Actors Inspection
(in-progress)
This feature allows inspecting registered actors on the debugger server.

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/docs/images/actors-todo.png)