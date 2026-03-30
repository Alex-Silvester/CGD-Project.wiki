The Driving Controller is the script that processes the player's input for the forklift.<br>

The next section looks at the important variables that affect the movement of the forklift and then at what the functions in the script do and a bit about how they do it.


## Variables
<details>
<summary>Movement Variables</summary>
<ul>
<li> <code>acceleration</code> - How fast the forklift accelerates
<li> <code>breakMultiplier</code> - When the forklift has no movement input, how many times greater will the breaking acceleration be compared to <code>acceleration</code>
<li> <code>maxSpeed</code> - The maximum speed the forklift can get up to
<li> <code>rotateSpeed</code> - How fast the forklift rotates when turning
</ul>
</details>
<details>
<summary>Ground Checking Variables</summary>
<ul>
<li> <code>groundCheckTransform</code> - The origin for the ray-cast that checks if the forklift is on the ground
<li> <code>groundMask</code> - The Layer(s) that the ray-cast checks for when looking for the ground
<li> <code>groundDistance</code> - The distance the ray-cast will check for the ground
<li> <code>wheelRadius</code> - The radius of the wheels that is added onto the <code>groundDistance</code> to account for their height<br> 
(may be removed as the <code>groundDistance</code> could be changed to account for this)
</ul>
</details>
<details>
<summary>Drifting variables</summary>
<ul>
<li> <code>maxRotation</code> - The maximum rotation in degrees That the forklift will be rotated when drifting
<li> <code>manualDriftAnim</code> - A boolean for whether there is an animation for the drifting being used or not (will be removed once an animation is made)
<li> <code>manualAnimationSpeed</code> - How fast the forklift manual animation happens
<li> <code>driftMultiplier</code> - How many times faster the rotation of the forklift should be when drifting
</ul>
</details>
<details>
<summary>Lift Variables</summary>
<ul>
<li> <code>liftSpeed</code> - How fast the forks will go up/down
<li> <code>minLiftPosition</code> - how low the forks will go in local coordinates
<li> <code>maxLiftPosition</code> - how high the forks will go in local coordinates
</ul>
</details>
<details>
<summary>Other References</summary>
<ul>
<li> <code>lookAtTransform</code> - Where the camera looks at on the forklift
<li> <code>cameraForwardPos</code> - The default position the camera will go to when there is no obstruction and looking forward
<li> <code>cameraReversePos</code> - The default position the camera will go to when there is no obstruction and looking backward
</ul>
</details>

## Functions
<details>
<summary>Updating Functions</summary>
<ul>
<li> <code>GroundCheck</code> - Performs a ray-cast to check whether the forklift is on the ground and assigns it to <code>isGrounded</code> 
<li> <code>updateMove</code> - Updates the speed of the forklift based on the player's input and sets the rigidbody's linear velocity
<li> <code>updateRotate</code> - Updates the rotation of the forklift including regular turning and drifting
<li> <code>handleLift</code> - Handles the position of the fork on the forklift and whether it is rising of falling
<li> <code>repositionCameraTransforms</code> - Repositions the transform that the camera should go to so that it doesn't go through walls
</ul>
</details>
<details>
<summary>Input Functions</summary>
<ul>
<li> <code>OnMove</code> - Updates the <code>movingValue</code> of <code>movement</code> and <code>sign</code> if the forklift is grounded
<li> <code>OnTurn</code> - Updates the <code>turningValue</code> of <code>movement</code>
<li> <code>OnDrift</code> - Negates that value of the <code>drifting</code> variable whenever it is called
<li> <code>OnLift</code> - Negates that value of the <code>lifting</code> variable whenever it is called
<li> <code>OnLook</code> - Changes the transform that the camera should face based on the value of <code>direction.y</code>
<li> <code>OnInteract</code> - Attempts to pick up a forklift and then attempts to pick up a crate
</ul>
</details>
<details>
<summary>Other Functions</summary>
<ul>
<li> <code>setPlayerGamepad</code> - Allows the current gamepad of the player to be set
<li> <code>Awake</code> - Gets the rigidbody and audioEnabler from the gameobject, updates the camera's positions and detaches the camera from the object
<li> <code>Update</code> - Runs the Update Functions and resets the forklift's rotation so it doesn't tip over 
<li> <code>OnDrawGizmos</code> - Draws the ground checking ray-cast and whether it is colliding with the ground (Green) or not (Red)
</ul>
</details>

## Adjusting drifting particles
The logic behind adjusting the drift particles are handled by the `DriftingEffectsController`. This can be found on the forklift prefab under Forklift/Body/Drift Particles. 
To adjust the particles themselves, edit the "Tyre Emitter" prefab, found under Assets/Project Data/Prefabs/Forklift/Tyre Emitter. There are four game objects which each hold a Particle System component. For more information on how to edit them, see the [Unity documentation on the Particle System component](https://docs.unity3d.com/6000.3/Documentation/Manual/class-ParticleSystem.html).