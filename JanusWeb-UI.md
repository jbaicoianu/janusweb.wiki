# NOTE - this article is a WORK IN PROGRESS, and currently serves only as a dump of information on how the system is developed

# JanusWeb UI
The upcoming (Dec 2017) JanusWeb release includes a brand new UI system which can be customized to your needs.

## Concepts
The UI is defined in JSON files which specify a number of sections which control dependency loading:
 * include - pull in other UI configs before processing our own
 * templates - HTML templates which can be use by this component
 * css
 * scripts
 * apps




## Default UI
default.json:
```json
{
  "templates": {
    "janusweb.ui": "./default.html"
  },
  "css": [
    "./themes/default.css"
  ],
  "scripts": [
  ],
  "apps": {
    "navigation":   "./apps/navigation/navigation.json",
    "chat":         "./apps/chat/chat.json",
    "inventory":    "./apps/inventory/inventory.json",
    "avatar":       "./apps/avatar/avatar.json",
    "notifications":"./apps/notifications/notifications.json",
    "settings":     "./apps/settings/settings.json"
  }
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