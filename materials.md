## Basic material ##

A [basic material](http://threejs.org/docs/index.html#Reference/Materials/MeshBasicMaterial) is a plain matte colored material, nothing fancy. It doesn't react to light in any way but always stays bright as the sun in a clear sky.

```
var parameters = {
  color: 0xffffff,
  map: someOptionalTexture,
  wireframe: false
}
```
