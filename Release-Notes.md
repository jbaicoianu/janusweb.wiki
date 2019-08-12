## 1.5

* JanusWeb 1.5
	* New Features
		* Package Repository
			* Dynamic dependency resolution for rooms and scripts
				* JML
					* ```<room require="treasurechest">```
				* Script
					* ```room.require('treasurechest').then(...)```
		* Billboard attribute
			* Lock objects to face towards camera, aligned to the specified axis
				* JML
					* ```<object billboard="y">```
				* Script
					* ```room.objects['foo'].billboard = 'y'```
					* ```room.createObject('object', { id: 'plane', billboard: 'y' })```
		* Generative geometry
			* Specify custom lists of vertices, face indices, normals, and uvs to generate new geometry via scripts
				* JML
					* ```<assetobject mesh_verts="..." mesh_faces="..." mesh_normals="..." mesh_uvs="..." />```
				* Script
					* ```room.loadNewAsset('object', { id: 'mycustomgeo', mesh_verts: [...], mesh_faces: [...], mesh_normals: [...], mesh_uvs: [...] })```
		* Depth buffer controls
			* Control whether an object writes to or tests against the depth buffer.Â  Can be used to resolve transparency problems and overlay effects
				* JML
					* ```<object id="spookyghost" depth_write="false" depth_test="false" />```
				* Script
					* ```room.createObject('object', { id: 'spookyghost', depth_write: false,depth_test: false })```
		* Texture offset/repeat/rotation
			* Allows you to alter texture scaling and rotation via object attributes.Â  Can be used to create repeated tiling textures, or to implement atlasing or sprite animation strips.
				* JML
					* ```<object id="plane" image_id="grass" texture_repeat="10 10" />```
				* Script
					* ```let sprite = room.createObject('object', { id: 'plane', image_id: 'spritesheet01', texture_repeat: [1/numframes, 1]});```
					* ```sprite.update = (dt) => { if (frametime + dt >= nextframe) { sprite.texture_offset.x = framenum++ % numframes; nextframe = now + frametime; } }```
		* Tonemapping
			* More control over the output of your scene via tonemapping_type tonemapping_exposure.Â  Changing this dynamically can be used to simulate eyes adjusting between dark and light areas.
				* JML
					* ```<room tonemapping_type="acesfilmic" tonemapping_exposure=".4">```
				* Script
					* ```room.tonemapping_exposure = .5;```
		* New Editor
			* Improved editor UI adds in-scene manipulator widgets and improved keyboard/mouse controls for posing objects in the scene
		* DAT support
			* In supported browsers, you can now load dat:// URLs directly, and all room assets will be loaded directly from DAT.
		* Per-object control contexts
			* When defining custom objects, control contexts can be used to define special keyboard, mouse, and gamepad bindings that apply when your object is active.Â  For example, the player has its own default control context which implements WASD movement, but if the player enters into a car, the car can activate its own control context which captures WASD to drive the car while the player sits inside
				* Script
					* ```// TODO - write a control context example```
		* Event bubbling for custom events
			* When your custom object emits custom events, these events now bubble up to the room unless otherwise specified.Â  This allows for objects to respond to events which were thrown somewhere else in the room, without having to know ahead of time who was going to throw it.
				* Script
					* ```// TODO - write an event bubbling example```
		* Toon shading (experimental)
			* Uses MeshToonMaterial to give objects a simple celshaded lighting model
				* JML
					* ```<room toon="true">```
		* Room "flying" option
			* Control whether player is flying or if they are walking.Â  Default is currently flying, disabling this will enable gravity so make sure you have a collision mesh that works well.
				* JML
					* ```<room flying="false">```
				* Script
					* ```button.onclick = (ev) => room.flying = !room.flying;```
		* Vertex colors
			* If a 3d object provides vertex colors, we will now use them!
		* Custom shader support
			* Define custom shaders using markup which references external .glsl files.Â  Specify custom uniforms and attributes in markup, and change their values in code.
				* JML
					* ```<AssetShader id="plasma" vert_src="plasma-vertex.glsl" frag_src="plasma-fragment.glsl" />```
					* ```<object id="torus" shader_id="plasma" />```
				* Script
					* ```// TODO - show how to manipulate uniforms on objects with custom shaders```
		* Expose player view frustum
			* Room scripts can now access the player's current view frustum using player.getViewFrustum()
				* Script
					* ```let frustum = player.getViewFrustum(); if (frustum.containsPoint(myobject.pos)) { /* do something cool! */ }```
		* Model loading optimizations
			* Reduced memory usage and time while transferring 3d models from asset workers.
		* Physics debugging tool
			* Activate physics debug mode to see colliders overlaid on the visible scene, as well as visual debug info about each object's projectile motion, active forces, and collisions as they happen.
		* Updated to Three.js r107
		* Mesh colliders
			* Per-triangle collision detection for mesh colliders.Â  Currently works with spheres, needs more work for cubes, cylinders, etc.
				* JML
					* ```<object id="level01" collision_id="level01-collider" />```
		* Particle system improvements
			* Support for per-particle color, opacity, and size
				* Script
					* ```myparticles.setPoint(i, newpos, newvel, newaccel, newcol, newsize, newopacity)```
	* Bugfixes
		* Emissive material fixes
		* Better sbs3d / ou3d video support
		* Changing color in script doesn't affect subobjects
		* Fixed assets.json loading race condition
		* Safari fixes
		* Fixed equirect screenshots
	* New Demos
		* DWebCamp
			* A custom experience built for the Decentralized Web Camp event in July 2019Â  Demonstrates a number of new components such as and , which make use of the package repository system.
		* Depth buffer test
			* An example of how to use depth_write and depth_test
				* [https://vesta.janusvr.com/bai/depth-buffer-control-test](https://vesta.janusvr.com/bai/depth-buffer-control-test)
		* Mesh collider test
			* Demonstration of mesh colliders and the physics debug system
				* [https://vesta.janusvr.com/bai/mesh-collider-test](https://vesta.janusvr.com/bai/mesh-collider-test)
		* Force generator test
			* Demonstrates the use of force generators
				* [https://vesta.janusvr.com/bai/force-generator-test](https://vesta.janusvr.com/bai/force-generator-test)
	* New Elements
		* 
		* 
		* 
		* 
		* 
		* 
		* 
		* 
		* 
		* 
			* 
			* 
			* 

## 1.1.14
- Fixed errors with ghost objects

## 1.1.13
- Fixed error while starting portal objects

## 1.1.12
- Fix for child objects not initializing properly
- Fixed double click event bug
- Fixed websurface accidentally re-stealing focus after clicking out
- Rotation fixes

## 1.1.11
- Added experimental teleporter (click-and-hold, move to aim, release to jump)
- tex/tex0 fixes
- xdir/ydir/zdir orthonormalization is now consistent with native
- rotation / rotation_order
- ongazeenter / ongazemove / ongazeleave / ongazeactivate events (see https://docs.google.com/document/d/10AuBi7IhdPv6koolGJdT2_8AK9JeOgsU_yRVtW-IN5g for proposal, TODO - turn this into docs)
- room.raycast() and object.raycast() (see https://docs.google.com/document/d/1Nm0CBd70fiuLwGGdC3UpOLg35FimyWa6ARO3uq41P8A/edit for proposal, TODO - turn this into docs)
- Improved Leap Motion support (desktop + HMD mount) options now available via config panel
- Emissive map support
- object.class parameter
- object.addClass() / removeClass() / hasClass()
- room.class parameter
- room.addClass() / removeClass() / hasClass()
- player.addForce() / removeForce()
- Sound fixes
- Custom element improvements/bugfixes
- Improved ghost asset handling
- Support for creating dynamic AssetImages from <canvas> elements
- Support for non-localized sounds (<Sound /> without specifying pos="")
- Dynamic room.fog_col support
- Support for setting object alpha via object.col = V(r,g,b,a)
- Improved per-room asset tracking (no more asset naming conflicts between rooms)
- Asset loading bugs (spaces, multiple references, etc)
- Optimize asset loading worker thread management (use number of cores to determine number of workers, load minimal code into worker)
- Experimental collision enhancements
- JanusWeb one-liners (```<janus-viewer></janus-viewer>```, ```<janus-viewer-video360 src="..."></janus-viewer-video360>```, etc)
