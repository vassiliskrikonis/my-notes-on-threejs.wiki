## Perspective camera ##

```
var camera = new THREE.PerspectiveCamera(fov, aspectRatio, near, far);
```
Where `fov` is Field of View (in degrees -a good one is around 50 like the human vision), `aspectRatio` usually is `window.innerWidth/window.innerHeight` and `near`, `far` tell the camera the range that is visible. Good values are 0.1 and 1000 respectively.

The camera is used by the renderer to well... render things.
```
renderer.render(scene, camera);
```

The camera can be position around the 3d space by setting the position values (or using a Vector3 object)
```
camera.position.x = 50;
camera.position.y = 20;
camera.position.z = 40;
```
and three.js provides us an easy method to quicky turn the camera at the center of a scene or object like so `camera.lookAt(scene.position);`
