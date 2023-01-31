# Overview
sXR is designed to be as intuitive as possible. All commands are called by typing "sxr." + a keyword for whatever it is you're trying to do. For example, if I wanted to change an object's visibility:
![ideFill](https://github.com/unity-sXR/ReadmeImages/blob/main/ideAutofill.gif)

Any modern IDE will find commands with the keyword and display the code's docstring (which explains what the function does). In the above example, starting to type "sxr.visibility" brought up the command "ObjectVisibility" and the description, "Sets the object's visibility through (de)activating the MeshRenderer". The docstring also tells you the function can take in (GameObject gameObj, bool visibile) or (string objName, bool visible). If using the "string objName" option, sXR will search for any object with the provided name. The "GameObject gameObj" allows you to pass in the Unity game object (found with "sxr.GetObject") which can save some computational power by avoiding the object search. The second parameter "bool visible" will determine whether the specified object should be visible. 

Each of sxr's functions has an associated docstring. A list of all functions with a brief description is also available on the project's [ReadMe](https://github.com/unity-sXR/sXR#readme).

# Using SimpleXR
To use sXR's functions, you replace the scene's "Main Camera" with the sxr.prefab found in 'Assets/sxr/Prefabs/' folder. The prefab is composed of five components. 

## Experimenter Screen
[exp screen](https://github.com/unity-sXR/ReadmeImages/blob/main/experimenterScreen.png)
The experimenter's screen starts with the screen shown above. Here the researcher can specify the subject number and which Phase/Block/Trial to start on. After the start button is pressed, the "StartScreen" is hidden and the five "DisplayText" boxes are displayed on the experimenter's screen (but not the participants!). By default, Textbox1 contains the current "[Phase]-Block: trial(step)", Textbox2 contains the player's position, and Textbox3 displays the time remaining in the trial timer. Textbox4 and 5 can be changed with the "sxr.ChangeExperimenterTextbox" command and specifying the Textbox number. It is possible to override Textbox 1-3 by using the "sxr.UseDefaultExperimenterTextboxes" function.  
