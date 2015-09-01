RDP Inspector is a Firefox extension that intercepts [Remote Debugging Protocol](https://developer.mozilla.org/en-US/docs/Tools/Remote_Debugging) (RDP) and shows all data sent and received.

* The minimum required browser version is **Firefox 38**

[Install](https://github.com/firebug/rdp-inspector/releases) latest RDP Inspector (or get from [addons.mozilla.org](https://addons.mozilla.org/cs/firefox/addon/rdp-inspector/))

![](https://raw.githubusercontent.com/firebug/rdp-inspector/master/chrome/skin/classic/shared/icon64.png)

# Features
* Displaying RDP Packets
* Packet Details Inspection
* Filtering Displayed Packets
* Get Summary Data
* Get Stacktrace Info
* Search In Packet List
* Sending Test Packet
* Registered Actors Inspection
* Monitor WebIDE Connections (in-progress)

Are you missing a feature? Create [a report](https://github.com/firebug/rdp-inspector/issues)

## Start with RDP Inspector
You should see a new **RDP Inspector button** at the top-right corner of your browser window after installation (the final icon is under construction).

Clicking the down arrow on the right opens a pop-up menu with links and options (the same options can be accessed from the add-on preferences as well).

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/start-button.png)

Clicking the button opens RDP Inspector console window.

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/inspector-console.png)

## Packet Details Inspection
RDP Inspector shows also all packet properties as an expandable tree. There are two ways how to inspect packet details. Either select a packet in the list and see it in the **Packet Details** side panel or show packet details inline using an existing option.

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/packet-details.png)

## Filtering Displayed Packets
The list of packets can be easily filtered by typing into a **Search Box** located at the top right corner of the console window.

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/packet-filter.png)

The screenshots above shows how to filter the list to see only "listTabs" packets.

## Get Summary Data
RDP Inspector allows to get summary data at any time. Pressing the **Summary** button in the toolbar appends summary separator at the end of the list.

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/summary.png)

The screenshot above shows that 72 packets have been sent to the debugger server (total size 19,63 KB) and 95 packets have been received (total size 60,53 KB).

## Get Stacktrace Info
RDP Inspector allows to get stacktrace data to easily find which javascript code initiated the RDP communication:

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/packet-stack.png)

Clicking the filename opens it a new *View Source* window.

## Search In Packet List
Search in the packet list is also supported. Pressing the **Find** button in the toolbar opens standard browser search bar. See the following screenshot:

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/search.png)

## Sending Test Packet
This feature allows sending a custom packet to the debugger server. All you need to do is selecting the **Send Packet** side panel create packet properties and press the **Send** button.

In order to create a new packet property click on 'New...' (yellow) line at the top of the panel and type its name.

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/send-packet1.png)

As soon as you press the _Enter_ key the property is inserted at the end of the list.

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/send-packet2.png)

The default value is set to _undefined_ and you can change it by clicking at the value text. Strings need to be inserted within quotes and new objects (JSON packet sub tree) can be crated by typing `{}` into the value input box.

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/send-packet3.png)

When the packet is ready press the *Send* button and check out new packets displayed in the list.

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/send-packet4.png)

The screenshot above shows that our test properties has been sent. You can also see the response from the debugger server.

## Registered Actors Inspection
This feature allows inspecting registered actors on the debugger server.

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/actors-panel.png)

The Actors panel can be switched from *Main process* to *Child Process* or *Actors Factories* views using the select menu located in the panel toolbar:

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/actors-panel-select.png)

The *Actors Factories* view shows which *Actor class* creates actors with a defined *prefix*:

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/actors-factories.png)

All the Actors panel's views an be easily filtered by typing into a **Search Box** located at the top right corner of the console window:

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/actors-filter.png)

## Monitor WebIDE Connections

(in-progress)
This feature, once enabled from the addon preference or from the start button popup menu, allows monitoring of the RDP connections created from the WebIDE:

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/webide-monitor1.png)

![](https://raw.githubusercontent.com/wiki/firebug/rdp-inspector/images/screenshots/webide-monitor2.png)

Current Limitations:
- auto-open an RDP Inspector window everytime the WebIDE creates an RDP connection
- currently only one RDP Inspector window can be opened at any times
