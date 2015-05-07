## Axis Helper ##

From the documentation:

>An axis object to visualize the the 3 axes in a simple way.

```
var axisHelper = new THREE.AxisHelper(size);
```
where a good value for `size` should be between 5 and 20.

Axis | Color
-----|------
x    | red
y    | green
z    | blue

## Camera Helper

You can easily control the camera with the `OrbitControls.js` helper. Simply include the beforementioned script file and instantiate the helper.
```
var cameraControls = new THREE.OrbitControls(camera);
```

Then the only thing to do is to add to your `render` function after the `requestAnimationFrame` this line of code
```
cameraControls.update();
```

That's it! Mouse event catching, calculations etc are all handled by the helper. Easy peasy.
