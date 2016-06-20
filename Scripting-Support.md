The ability to specify a script in your JanusVR room definition is what really brings JanusVR worlds to life.  Implementing support for custom per-room scripts is going to be tough, but should be doable.

The following classes and functions are available to user scripts, and will need to be implemented:
### Classes ###
- ```window.janus```
- ```window.room```
- ```window.player```
- ```window.Vector```

### Functions ###
- ```window.translate(v1, v2)```
- ```window.scalarMultiply(v, n)```
- ```window.cross(v1, v2)```
- ```window.normalized(v)```
- ```window.distance(p1, p2)```
- ```window.equals(v1, v2)```
- ```window.removeKey(dict, key)```
- ```window.print(value)```
- ```window.debug(value)```
- ```window.uniqueId()```

# Proxy Objects
In order to expose a clean public API for user scripts, we're going to use ES6 ```Proxy``` objects.  We already have Elation Engine components to represent all the classes we need to expose, so by using a ```Proxy``` object we can expose only the functions needed by the scripts, and provide an API that is consistent with the native JanusVR scripting engine without having to refactor engine code.

```javascript
scriptobjects['room'] = new elation.proxy(currentroom, {
  url:           ['property', 'url', { readonly: true}],
  objects:       ['property', 'jsobjects'],
  cookies:       ['property', 'cookies'],
  walk_speed:    ['property', 'properties.walk_speed'],
  run_speed:     ['property', 'properties.run_speed'],
  jump_velocity: ['property', 'properties.jump_velocity'],
  gravity:       ['property', 'properties.gravity'],

  createObject:  ['function', 'spawn'],
  removeObject:  ['function', 'remove'],
  addCookie:     ['function', 'addCookie'],
  playSound:     ['function', 'playSound'],
  getObjectById: ['function', 'getObjectById'],
  
  onLoad:        ['callback', 'room_load'],
  update:        ['callback', 'engine_frame'],
  onCollision:   ['callback', 'physics_collide'],
  onClick:       ['callback', 'click'],
  onMouseDown:   ['callback', 'mousedown'],
  onMouseUp:     ['callback', 'mouseup'],
  onKeyDown:     ['callback', 'keydown'],
  onKeyUp:       ['callback', 'keyup']
});
```