Creating a Janusweb release involves several steps.  This page intends to document them all, with the goal of automating them end-to-end.

## Dependencies 
JanusWeb depends on several other projects, if there have been any changes to these they'll need to go through their own release process, and published to npm.
 * elation
 * elation-engine
 * elation-share
 * cyclone-physics

## JanusWeb
```bash
$ git clone https://github.com/jbaicoianu/janusweb.git
$ cd janusweb
$ npm run build
```

## JanusWeb-Electron
The Electron app should be built with auto-updating capabilities.  The client should ship with the latest JanusWeb release bundled, and after being installed will regularly check for updated versions of the JS client.  This will be done by checking for a URL, https://web.janusvr.com/versions.json which will keep a list of current versions, and the client can check to see if any updates are needed.  New versions will be downloaded automatically, and cached locally.