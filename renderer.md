Three.js provides us with different types of renderers, the fastest one being the WebGL renderer. Others include canvas, css and svg renderers but with minimal hardware acceleration.

## WebGL ##

```
var renderer = new THREE.WebGLRenderer();
renderer.setClearColorHex(0xeeeeee);
renderer.setSize(width, height);
```

For a full screen scene you need to `setSize(window.innerWidth, window.innerHeight)`

If you want to add shadows to your scene you should enable shadows in the renderer

```
renderer.shadowMapEnabled = true;
```
