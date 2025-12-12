# Project Standards
Here are the standards that we are using to keep our codebase clean and consistent
## Naming Conventions
### Variables
We are following the Unity standard for variable naming by using _Camel Case_ so unity can properly format the variable names in the component editor
```c#
//This is an example of naming a variable
public Vector3 playerPosition = new Vector3();
```
### Functions
For functions, we are also using _Camel Case_ due to the majority of our team already using this case
```c#
//This is an example of naming a function
public float getVectorMagnitude(Vector3 vector)
{
    //Code ommitted for brevity...
}
```
### Scripts/Classes
Scripts and classes will use _Pascal Case_ as it is standard among many languages
```c#
class PlayerController : Monobehaviour
{
    //code omitted for brevity
}
```
## Commenting (suggested)
Code that is difficult to read or understand should be commented. If there is a block of code or a system that is difficult to understand that you see, ask the person who created the script(s) and comment it so it is more readable and easier to understand
### Function commenting
If there is a comment made above a function, about the function beneath, using three forward slashes is recommended as it gives the function a tooltip when it is hovered over in any script that uses it
### Script Commenting
Commenting the code in scripts and their functions should be used to clarify the code being run while not being too long or wordy

### Example
Here is an example of commenting using the commenting suggestions above. (This is mildly over the top for the function given and is used purely as an example for more complicated functions)
```c#
//Example of commenting a function

///Gets the magnitude (length) of the vector "inVector"
public float getVectorMagnitude(Vector£ inVector)
{
    //squaredSum adds together the squared values of inVectors's x, y, and z components
    float squaredSum = inVector.x * inVector.x + inVector.y * inVector.y + inVector.z * inVector.z;

    //mag is the magnitude (length) of inVector
    float mag = Mathf.sqrtf(squaredSum);

    return mag
}
```

This is an example of commenting that isn't recommended
```c#
private void move(Input in)
{
    // some kind of direction thing?? idk
    float x = in.x * Time.deltaTime; // multiply stuff because why not
    float y = in.y * Time.deltaTime + accYVel; // gravity? velocity? maths??? who knows

    // move the thing forward-ish, twice, because speed??
    cc.Move(transform.forward * x * Time.deltaTime); // hope this goes the way you want lol
    cc.Move(transform.up * -y * Time.deltaTime); // negative because up is down or whatever
}
```




