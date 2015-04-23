Each shape is usually created by creating a new `THREE.Mesh` object by passing the required geometry and [[material|materials.md]].

    var shape = new THREE.Mesh(geometry, material);

While `material` is more or less a one object fits all thing, each shape uses its own geometry.

## Cube ##

A cube derives from a box by setting equal dimensions.
While earlier versions of three.js used a `CubeGeometry` object, now a more generalized version `BoxGeometry` is used.

## Box ##

```
var boxGeometry = new THREE.BoxGeometry(width, height, depth);
var box = new THREE.Mesh(boxGeometry, material);
```

## Plane ##

A plane is a simple 2d plane, usually depicting ground or any flat surface. It is a plane after all...

```
var planeGeometry = new THREE.PlaneGeometry(width, height);
var plane = new THREE.Mesh(planeGeometry, material);
```

~~**Tip** Each plane is created on the XZ plane so you need to rotate it if you need to face the camera
plane.rotation.x = Math.PI; // rotate on x axis to face camera~~

Recent versions of three.js will show a warning that its best to use `PlaneBufferGeometry` to save memory. For simple materials it's not a problem. But to use a plane for a 2d overlay or background you could use a specially designed `Sprite` object.

## Sprite ##

>A sprite is a plane in an 3d scene which faces always towards the camera

    var sprite = new THREE.Sprite(material);

The thing with sprites though is that they default to size (1,1,1) so you probably need to resize them.

    sprite.scale.set(width, height, 1);
