Add the MeanTween component to a GameObject to animate it

**### Properties:**

* **Tween Name**: a custom name for the animation
* **Object To Tween**: The object to animate, is set to the current GameObject by default, but can also be another GameObject
* **Play On Awake**: Whether or not to start the animation when the scene starts
* **Tween Type**:
    * Move: Tween the Position of the GameObject Transform
    * Rotate: Tween the Rotation of the GameObject Transform
    * Scale: Tween the Scale of the GameObject Transform
    * Sprite Alpha: Tween the alpha value of a Sprite Renderer.
    * Sprite Color: Tween the color of a Sprite Renderer.
    * Component Field Value: Tween any numerical value on any component of the GameObject to tween.
* **Ease Type**: The way to ease the tween at the start, end or both
* **Loop Type**: Should the tween loop once or multiple times and in what way (restart or ping pong)
* **Infinite loop**: Infinite or a specific number of loops.
* **Space**: Tween Transform values in local or global space.
* **Additive**: Should the target values be added to the current value or should they be used literally
* ** Rotate Around Axis (only for Rotate)**: true or false, when true: choose axis x, y or z
* **Target**: Type of target depend on the Tween Type:
    * Move & Scale: x, y, z
    * Rotate: degrees
    * Sprite Alpha: alpha
    * Sprite Color: color
* **Duration**: duration of the animation in seconds
* **Ignore Time Scale**: Should the timescale be ignored (e.g. Animation while game is paused)

**### Events:**

* On Start
* On Update
* On Complete

