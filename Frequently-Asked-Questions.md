This is a place to ask any questions you might have as you're learning to build with JanusWeb.

* How do I use the component repository?
   * Markup:

        ```xml
        <room require="water pushbutton slider">
          <water js_id="ocean" />
          <slider pos="1 2 3" min="0" max="256" name="opacity" onchange="room.objects['ocean'].opacity = this.value" />
        </room>
        ```

   * Code:

        ```javascript
        room.require(['linesegments', 'labelset']).then(() => { 
          ...
        });
        ```

* How do I define objects with custom behaviors?
   * Register a custom element:

        ```javascript
        room.registerElement('mything', {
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

* How do I make custom geometry?

        ```javascript
        let geometry = new THREE.BufferGeometry();
        let material = new THREE.MeshPhongMaterial({color: 0x00ff00});
        let mesh = new THREE.Mesh(geometry, material);
        room.loadNewAsset('object', { id: 'mything', object: mesh });
        let mything = room.createObject('object', { id: 'mything' });
        ```

* How do I set the default avatar for my room?
* What file formats are supported?
* Can I run my own presence server?
* How do I add interactive elements to my room?
* Can I customize the UI?
* How do I sync room changes across the network?
* Can I generate custom rooms using code instead of markup?
* How do I use edit mode?
* How do I make my room load faster?
* Can I attach objects to the player?
* Can I control the camera?
* Can I render different views of the same scene, eg, to make a top-down minimap?

