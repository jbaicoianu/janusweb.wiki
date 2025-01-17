One of the most powerful features of JanusWeb is that any room can extend the markup with its own custom elements. Janus comes with a number of basic building blocks for you to build your experience with - `<object>`, `<image>`, `<particle>`, etc, and using room scripts you can add logic which uses instances of these built-in elements to do all kinds of things. But beyond a certain point, it becomes difficult to manage too many of these objects with room scripts alone.

Custom elements are the solution to this problem. Instead of all of our logic existing at the room level, we can define custom elements which have self-contained logic, where each instance of the object is responsible for controlling itself, and we can create any number of instances of these objects in our room's markup or scripts. This is similar in concept to Unity's prefabs, or Blueprint classes in Unreal Engine.

To define a custom element, we can write some code like this, and put it in a file, let's call it `things.js`:
```javascript
room.defineElement('my-custom-thing', {
  create() {
    // initialize object here
  },
  update() {
    // run any per-frame code here
  }
});
```

We can now create our objects in markup:
```xml
<janus-viewer>
  <assets>
    <assetscript src="things.js" />
  </assets>
  <room use_local_asset="room1">
    <my-custom-thing pos="0 0 4" col="purple" />
  </room>
</janus-viewer>
```
or in another room script:
```javascript
let mything = room.createObject('my-custom-thing');
```

![image](https://github.com/user-attachments/assets/0a717fe0-1e60-4516-9c17-dfeab12663db)
Of course, this basic object doesn't do anything, it doesn't even have any visible components. Let's extend it a bit, we'll make a cube that jumps in the air and explodes when clicked on.

Pay special attention to the fact that we use `this.createObject()` and not `room.createObject()` - this creates objects as children of our custom element, which means they'll follow that object around wherever we place them in the room. Custom elements can of course spawn objects at the room level, eg, a gun would spawn bullets in the room rather than as a child of the gun - but when defining our "prefab" objects, we generally want to be creating children, not orphans.

```javascript
room.registerElement('my-custom-thing', {
  cubesize: .5,
  jumpspeed: 10,
  explodedelay: 1500,
  explosionsize: 2,
  create() {
    // Create objects as children of our custom element
    this.cube = this.createObject('object', {
      id: 'cube',
      col: this.col, // pass through color from our base object's "col" attribute
      scale: V(this.cubesize),
      collision_id: 'cube'
    });
    this.cube.addEventListener('click', ev => this.jump());
  },
  update() {
  },
  jump() {
    this.vel.y = this.jumpspeed;

    // Add some gravity to the situation
    this.addForce('gravity', V(0, -9.8, 0));

    // Set our timer
    setTimeout(() => this.explode(), this.explodedelay);
  },
  explode() {
    // hide our cube...
    this.cube.visible = false;

    // and spawn a particle system to show some sparks
    this.sparks = this.createObject('particle', {
      vel: V(-this.explosionsize / 2),
      rand_vel: V(this.explosionsize),
      col: this.col,
      count: 100,
      rate: 100,
      duration: 3
    });
  }
});
```

![Peek 2025-01-17 12-32](https://github.com/user-attachments/assets/1a6c8770-d023-4d75-92e9-120e5079e406)

Great, it works - but the real power of building this way is how easy it is to reuse this. Let's add a bunch more!

```xml
<janus-viewer>
  <assets>
    <assetscript src="things.js" />
  </assets>
  <room use_local_asset="room1">
    <my-custom-thing pos="0 0 4" col="purple" />
    <my-custom-thing pos="-1 0 6" col="yellow" />
    <my-custom-thing pos="-1 0 3" col="orange" cubesize=".4" />
    <my-custom-thing pos="2 0 5" col="purple" cubesize="1.2" jumpspeed="15" explodedelay="500" />
    <my-custom-thing pos="-2 0 4" col="red" />
    <my-custom-thing pos=".5 0 6" col="green" />
    <my-custom-thing pos="-.5 0 8" col="blue" />
    <my-custom-thing pos="0 0 7" col="black" />
  </room>
</janus-viewer>
```
![Peek 2025-01-17 12-37](https://github.com/user-attachments/assets/ddb5afca-095e-43f3-b610-ebef5e3c48bf)

As you can see, we can now create any number of our custom things, with different parameters, and they all work independently of each other without having to write any additional code to manage them. Each one is responsible for maintaining its own state - this behavior can be as complex as we need it to be for whatever it is we're building.