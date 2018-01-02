# NOTE - this article is a WORK IN PROGRESS, and currently serves only as a dump of information on how the system is developed

# JanusWeb UI
The upcoming (Jan 2018) JanusWeb release includes a brand new UI system which can be customized to your needs.

## Concepts
The UI is defined in JSON files which specify a number of sections which control dependency loading:
 * includes - pull in other UI configs before processing our own.  Useful for including "apps"
 * templates - HTML templates which can be use by this component
 * css - styling info for this component
 * scripts - javascript for this component, usually defines one or more custom HTML elements which implement the app's behavior

## Default UI
default.json:
```json
{
  "includes": [
    "./apps/navigation/navigation.json",
    "./apps/chat/chat.json",
    "./apps/inventory/inventory.json",
    "./apps/avatar/avatar.json",
    "./apps/notifications/notifications.json",
    "./apps/settings/settings.json"
  ],
  "templates": {
    "janusweb.ui": "./default.html"
  },
  "css": [
    "./themes/default.css"
  ],
  "scripts": [
  ]
}
```

default.html
```html
<ui-panel top="1" left="1">
  <janus-ui-navigation></janus-ui-navigation>
</ui-panel>
<ui-window title="Inventory" top="1" right="1">
  <janus-ui-inventory></janus-ui-inventory>
</ui-window>
<ui-window title="Chat" bottom="1" left="1">
  <janus-ui-chat></janus-ui-chat>
</ui-window>
<ui-panel bottom="1" right="1">
  <ui-buttonbar>
    <ui-button>Share</ui-button>
    <ui-button>Expand</ui-button>
    <ui-button>WebVR</ui-button>
    <ui-button>Config</ui-button>
  </ui-buttonbar>
</ui-panel>
```

# Proposed WebUI Apps
## janus-ui-inventory
An extensible UI for showing "asset palettes", allowing drag-and-drop object creation from multiple sources

![Inventory Mockup](https://i.imgur.com/UYBBd1r.png)

## janus-ui-splash
A splash screen to orient the user and give them some ideas about where to go.

![Splash Screen Mockup](https://i.imgur.com/U680BCJ.png)

## janus-ui-avatar
UI for changing and viewing your avatar

## janus-ui-bookmarks
Grid of bookmarked rooms

## janus-ui-navigation
Main navigation element.  Contains a loading indicator, a URL bar, and notifications into one element.

![Navigation Panel](https://i.imgur.com/xwOdhEo.png)

## janus-ui-notifications
A component for showing messages to the user, triggered by events in the client

## janus-ui-partymode
A list of users whose locations are discoverable

## janus-ui-popular
A grid of currently-popular rooms

![Popular Rooms Mockup](https://i.imgur.com/8UQYT5c.png)

## janus-ui-settings
Dialog for changing client settings

## janus-ui-virtualgamepad
An on-screen virtual gamepad for touchscreen devicees

## janus-ui-chat
Text-based chat UI.  Could possibly integrate a user list and VOIP controls.

## janus-ui-sounds
An interface for changing sound parameters (mute/unmute, set volume, VOIP, etc).  Proposed behavior is that client starts muted by default, and if a room attempts to play a sound while muted, this UI shows a small non-obtrusive notification.
