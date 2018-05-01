UI Apps are packages which let the user can add to their client to extend its functionality.  These allow you to add more advanced capabilities to the client, in a way which allows the user to bring these tools with them to other worlds.  Apps can be used to provide improved editing functionality, bring in data from external sources, display information about the world or the player, or layer additional functionality such as VOIP, screen capture, streaming, etc.

JanusWeb comes with a default set of apps, which provide the basic functionality of the client.  These include apps like navigation, which provides a smart URL bar with a loading progress indicator and built-in autosuggest; chat, which provides text chat functionality; or inventory, which lets users access 3D models from Google Poly, Sketchup, or other data sources.

In addition to the included apps, users can install apps from third parties as well.  This opens up the platform to allow other users to improve the functionality of the client without having to modify the engine, and they can share their apps with other users and try out new ways of interacting.

Creating a custom app is simple if you already know some basic HTML and Javascript - you can build your apps out of standard HTML elements.  In addition, we take advantage of HTML5 Web Components features, which allow us to define new HTML elements which extend the browser's built-in functionality.  

For example, HTML doesn't have a tag which represents a tabbed content control.  If you want tabs in HTML, you have to build them out of other elements, style them, and attach some JS to them.  Web Components let us define a new custom HTML element, ```<ui-tabs>```, and then we can define any number of ```<ui-tab label="My Tab">...</ui-tab>``` elements within it.  This makes it super easy to reuse these controls as many times as you want on a page - they can be nested and arranged to create more complex UIs out of the basic building blocks.

## Defining your App
```js
{
  // Apps can include other apps!
  // Format: { "myapp": "path/to/myapp.json", ... }
  "apps": {
  },

  // A list of HTML files to load into named templates.
  // Paths that begin with ./ are loaded relative to their app's json file
  // Format: { "myapp.item": "./item.html", ... } 
  "templates": {
  },

  // After the dependencies above have been loaded, load the following scripts and CSS
  // Paths that begin with ./ are loaded relative to their app's json file
  // Format: [ "./someLibrary-1.2.3.js", "./myapp.js" ]
  "scripts": [
  ],
  // Format: [ "./myapp.css" ]
  "css": [
  ],

  // List the components that this app exports
  "components": [
  ]
```