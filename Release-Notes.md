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
