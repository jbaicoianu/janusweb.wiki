This is a place to ask any questions you might have as you're learning to build with JanusWeb.

## How do I use the component repository?
   * Markup:

        ```xml
        <room require="water pushbutton slider">
          <water js_id="ocean" />
          <slider pos="1 2 3" min="0" max="1" name="opacity" onchange="room.objects['ocean'].opacity = this.value" />
        </room>
        ```

   * Code:

        ```javascript
        room.require(['linesegments', 'labelset']).then(() => { 
          ...
        });
        ```

## How do I define objects with custom behaviors?
Register a custom element in a JS file:

```javascript
room.registerElement('mything', {
  customattribute: 'defaultvalue',
  create: function() {
    ...
  },
  update(dt) {
    ...
  },
  customBehavior() {
    ...
  },
);
```

Then pull it into your room as many times as you need:

```xml
<fireboxroom>
  <assets>
    <assetscript src="mything.js"/>
  </assets>
  <room>
    <mything id="thing1" pos="-1 0 0" customattribute="foo" />
    <mything id="thing2" pos="1 0 0" customattribute="bar" />
  </room>
</fireboxroom>
```

You can also spawn them in scripts:

```javascript
let mynewthing = room.createObject('mything', { pos: V(1,2,3), customattribute: 'hello' });
```


## How do I make custom geometry?

```javascript
let geometry = new THREE.BufferGeometry();
let material = new THREE.MeshPhongMaterial({color: 0x00ff00});
let mesh = new THREE.Mesh(geometry, material);
room.loadNewAsset('object', { id: 'mything', object: mesh });
let mything = room.createObject('object', { id: 'mything' });
```

## How do I set the default avatar for my room?
## What file formats are supported?
   * objects: glTF, OBJ, STL, PLY, DAE, FBX, VRML
   * images: JPG, PNG, GIF, SVG, BMP
   * sounds: mp3, ogg, wav
   * video: mp4, webm
## Can I run my own presence server?
   * Yes, and we encourage you to do so!  The default presence server is community-run and can only support 20-30 people in a room before it starts reaching its limits.  If you're planning on hosting worlds and expect to get a lot of traffic, we recommend you set up your own server.  You can also add custom behavior to your server, see https://github.com/janusvr/janus-server for more details
## How do I add interactive elements to my room?
   * The recommended way to add interactivity is to define custom elements which represent various entities in your world.  For example, if you want to add monsters to your world, it might look something like this:

        ```javascript
        room.registerElement('monster', {
          create() {
            this.model = this.createObject('object', { id: 'zombie-model' });
          },
          update(dt) {
            if (this.findPlayerNearby()) {
              this.beginAttack();
            } else {
              this.idle();
            }
          },
          findPlayerNearby() {
            // Fill this in, it depends on your game!
          },
          beginAttack() {
            // This can do whatever you want it to
          },
          idle() {
            // Here we just stand around and growl every once in a while until we see something
          }
        });
        ```

   * You can also add event listeners to existing objects to add custom behavior in response to actions.  The following event listeners are supported:
      * ```onmouseover``` ```onmouseout``` ```onmousemove``` ```onclick``` ```onmousedown``` ```onmouseout```
      * ```ontouchstart``` ```ontouchmove``` ```ontouchend```
      * ```ongazeenter``` ```ongazemove``` ```ongazeleave``` ```ongazeactivate```
      * ```oncollision``` ```ontrigger```
      * ```onobjectchange```
      * ```oncreate``` ```onupdate```
      * ```onloadstart``` ```onloadprogress``` ```onload```

## Can I customize the UI?
## How do I sync room changes across the network?
## Can I generate custom rooms using code instead of markup?
## How do I use edit mode?
## How do I make my room load faster?
## Can I attach objects to the player?
## Can I control the camera?
## Can I render different views of the same scene, eg, to make a top-down minimap?

