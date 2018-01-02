# NOTE - this article is a WORK IN PROGRESS, and currently serves only as a dump of information on how the system is developed

# JanusWeb UI
The upcoming (Dec 2017) JanusWeb release includes a brand new UI system which can be customized to your needs.

## Concepts
The UI is defined in JSON files which specify a number of sections which control dependency loading:
 * includes - pull in other UI configs before processing our own
 * templates - HTML templates which can be use by this component
 * css
 * scripts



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

## janus-ui-chat
## janus-ui-splash
A splash screen to orient the user and give them some ideas about where to go.

![Splash Screen Mockup](https://i.imgur.com/U680BCJ.png)
## janus-ui-avatar
## janus-ui-bookmarks
## janus-ui-navigation
## janus-ui-notifications
## janus-ui-partymode
## janus-ui-popular
## janus-ui-settings
## janus-ui-virtualgamepad
## janus-ui-sounds
