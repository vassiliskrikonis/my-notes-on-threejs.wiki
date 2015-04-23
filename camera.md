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


## Orthographic camera

With an orthographic camera you create an isometric look. Depth, distance from the camera doesn't effect the size of the objects. That is why it's the recommended camera for creating background and gui scenes.

```
var camera = new THREE.OrthographicCamera(left, right, top, bottom, near, far);
scene.add(camera);
```

**Note**
`left`, `right`, `top`, `bottom` refer to the borders of the camera viewport from the **center** of the screen. That they are usually set as follows for a fullscreen camera

```
left = -window.innerWidth/2;
right = window.innerWidth/2;
top = window.innerHeight/2;
bottom = -window.innerHeight/2;
```

**Remember** to add your camera to your scene. Just because you use pass it as a parameter to the `render()` call of the renderer doesn't mean that it's not dependable on the scene.
