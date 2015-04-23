Welcome to the my-notes-on-threejs wiki!

These are the basic steps to use threejs.

First, we have a scene (or multiple scene to be combined which need their own separate lights).

    var scene = new THREE.Scene();

A scene needs to be rendered, so lets configure the [[renderer|renderer]]
```
var renderer = new THREE.WebGLRenderer();
renderer.setClearColorHex(0xEEEEEE);
renderer.setSize(width, height);
```
A full window scene then needs `window.innerWidth` and `window.innerHeight` instead of `width` and `height` respectively.
