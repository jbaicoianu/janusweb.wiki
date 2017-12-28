As part of our efforts to improve the JanusWeb UI, now would be a good time to explain how the underlying UI system works.  JanusWeb is built on top of the Elation library, which provides a powerful component-based UI library which can be extended to build interactive elements.  

## Components
Everything in Elation is a "component".  Each of these components perform some specific function.  Components can be controlled programatically via their API, and fires events to notify other parts of the script when their status changes.  Components range from simple elements like ```ui.button``` and ```ui.input```, up to more complex application-specific components like ```janusweb.urlbar```, or ```engine.client```.  Components can inherit from other components, and they can also be composed of other components - for instance, ```janusweb.navigation``` might extend ```ui.panel```, and contain two ```ui.buttons``` and a ```janusweb.urlbar``` (which extends ```ui.input```, and can be used to add more advanced functionality like autocomplete, bookmarking, etc).

Here's a list of build-in components that Elation's UI library offers:

 |                        |                        |                             |                          |                         |
 |------------------------|------------------------|-----------------------------|--------------------------|-------------------------|
 | ```<ui-accordion>```   | ```<ui-combobox>```    | ```<ui-input>```            | ```<ui-panel>```         | ```<ui-tabs>```         |
 | ```<ui-base>```        | ```<ui-content>```     | ```<ui-keyvaluelist>```     | ```<ui-progressbar>```   | ```<ui-textarea>```     |
 | ```<ui-breadcrumbs>``` | ```<ui-contextmenu>``` | ```<ui-label>```            | ```<ui-radial>```        | ```<ui-togglebutton>``` |
 | ```<ui-buttonbar>```   | ```<ui-grid>```        | ```<ui-list>```             | ```<ui-scrollable>```    | ```<ui-toggle>```       |
 | ```<ui-button>```      | ```<ui-iframe>```      | ```<ui-listtest>```         | ```<ui-select>```        | ```<ui-togglepanel>```  |
 | ```<ui-checkbox>```    | ```<ui-image>```       | ```<ui-loader>```           | ```<ui-slider>```        | ```<ui-toolbox>```      |
 | ```<ui-checklist>```   | ```<ui-indicator>```   | ```<ui-loadingindicator>``` | ```<ui-spinner>```       | ```<ui-treeview>```     |
 | ```<ui-colorpicker>``` | ```<ui-infinilist>```  | ```<ui-pagination>```       | ```<ui-tabbedcontent>``` | ```<ui-window>```       |

And here's a list of components JanusWeb provides by default:

 |                                 |                                   |                                   |                                  |
 |---------------------------------|-----------------------------------|-----------------------------------|----------------------------------|
 | ```<janus-ui-navigation>```     | ```<janus-ui-urlbar>```           | ```<janus-ui-notifications>```    | ```<janus-ui-inventory>```          |
 | ```<janus-ui-virtualgamepad>``` | ```<janus-dialog-settings>```     | ```<janus-dialog-share>```        | ```<janus-dialog-avatar>```      |
 | ```<janus-dialog-chat>```       | ```<janus-dialog-bugreport>```    | ```<janus-dialog-source>```       | ```<janus-button-displaymode>``` |
 | ```<janus-button-fullscreen>``` | ```<janus-button-share>```        | ```<janus-button-settings>```     | ```<janus-button-sound>```       |
 | ```<janus-buttons-bugreport>``` |                     



We can use any of these components in our designs, and we can also extend them to add custom functionality if the included components don't fill all of our needs.

## Getting Started: Design
The first step when adding or changing UI elements is to look at the whole design and decide what elements are going to be needed to build it.  We start off with some simple sketches - we divide the screen up into areas where related functionality can be grouped together.  In this case, we want to have some navigation and notification functionality in the top left corner, some buttons for toggling simple actions (fullscreen, WebVR, sound, etc) down at the bottom, and then on the right we want to have a set of pull-out panels for more advanced tools - things like configuration, chat, edit mode tools, or other extensible functionalities.  For the purposes of this article, we'll focus on the navigation and notification section.

Let's take a closer look at this section.  We've got three main components here:
 * A nav bar which shows the title of the current page.  When focused, this should show the URL, and allow the user to change or input new URLs
 * A logo which also serves as a page load indicator.  This logo will be animated in various different ways to indicate the status of the page as it loads.  For instance, when the connection to the server is being established, maybe the logo pulses slowly.  Once we start receiving data, we stop pulsing, and the background starts to fill up with another color to indicate load progress.  Once the page load completes, the logo stops animating, and the background is green.  If any errors occur, the background turns yellow or red.
 * A notification section which displays recent notifications to the user.  Notifications should pop in at the end of the list, show for some number of seconds, and then disappear.  It should be possible to scroll back through previous notifications.

Pretty straightforward, but each of these is going to require its own custom component.  Perfect!  Let's start with the page load indicator.  Given a reference to the active room, we can attach event listeners to get info about the status as the room loads.  The room object is itself a component, which will emit the following events while loading:

 * room_load_queued
 * room_load_start
 * room_load_processing
 * room_load_processed
 * room_load_complete
 * room_load_progress
 * room_add_asset

We'll use these events to set our indicator's HTML class, then we can handle most of the styling for our various states in CSS.
```javascript
elation.component.add('janusweb.loadingindicator', function() {
  this.setRoom = function(room) {
    if (this.room !== room) {
      this.room = room;
      elation.events.add(room, 'room_load_queued', elation.bind(this, this.handleRoomLoadQueued));
      elation.events.add(room, 'room_load_start', elation.bind(this, this.handleRoomLoadStart));
      elation.events.add(room, 'room_load_processing', elation.bind(this, this.handleRoomLoadProcessing));
      elation.events.add(room, 'room_load_processed', elation.bind(this, this.handleRoomLoadProcessed));
      elation.events.add(room, 'room_load_complete', elation.bind(this, this.handleRoomLoadComplete));
      elation.events.add(room, 'room_load_progress', elation.bind(this, this.handleRoomLoadProgress));
      elation.events.add(room, 'room_add_asset', elation.bind(this, this.handleRoomAddAsset));
    }
  }
  
});
```