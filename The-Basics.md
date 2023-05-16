# Overview
sXR is designed to be as intuitive as possible. All commands are called by typing "sxr." + a keyword for whatever it is you're trying to do. For example, if I wanted to change an object's visibility:
![ideFill](https://github.com/unity-sXR/ReadmeImages/blob/main/ideAutofill.gif)

Any modern IDE will find commands with the keyword and display the code's docstring (which explains what the function does). In the above example, starting to type "sxr.visibility" brought up the command "ObjectVisibility" and the description, "Sets the object's visibility through (de)activating the MeshRenderer". The docstring also tells you the function can take in (GameObject gameObj, bool visibile) or (string objName, bool visible). If using the "string objName" option, sXR will search for any object with the provided name. The "GameObject gameObj" allows you to pass in the Unity game object (found with "sxr.GetObject") which can save some computational power by avoiding the object search. The second parameter "bool visible" will determine whether the specified object should be visible. 

Each of sxr's functions has an associated docstring. A list of all functions with a brief description is also available on the project's [ReadMe](https://github.com/unity-sXR/sXR#readme). 

Note: Most commands can be completed with a string version of a parameter. For example, using "sxr.PlaySound("mySound")" would search through all 'Resources' folders for a file named "mySound.xxx". For files, the file type extension is not included in the input string (i.e. the string should be "mySound" and not "mySound.mp3"). GameObjects, timers, sounds, images, and shaders can all be accessed by name in their various functions.

# Using SimpleXR
To use sXR's functions, you replace the scene's "Main Camera" with the sxr_prefab by right-clicking in the hierarchy to add a GameObject and clicking on simpleXR->sxr_prefab. It requires resources to be loaded into the asset folder. You may need to click to add the prefab twice if the assets didn't automatically load in upon installation. 

The prefab is composed of five components. 

## Experimenter Screen
![exp screen](https://github.com/unity-sXR/ReadmeImages/blob/main/experimenterScreen.png)
The experimenter's screen starts with the screen shown above. Here the researcher can specify the subject number and which Phase/Block/Trial to start on. After the start button is pressed, the "StartScreen" is hidden and the five "DisplayText" boxes are displayed on the experimenter's screen (but not the participants!). By default, Textbox1 contains the current "[Phase]-Block: trial(step)", Textbox2 contains the player's position, and Textbox3 displays the time remaining in the trial timer. Textbox4 and 5 can be changed with the "sxr.ChangeExperimenterTextbox" command and specifying the Textbox number. It is possible to override Textbox 1-3 by using the "sxr.UseDefaultExperimenterTextboxes" function.  

## UI Camera Assembly
![output assembly](https://github.com/unity-sXR/ReadmeImages/blob/main/outputCameraAssembly.png)
The output camera is the main camera, and does not display anything besides UI elements and has two associated canvases. The main canvas also has many available spots to display images or text with "sxr.DisplayImage" and "sxr.DisplayText". If SXR_USE_SINGLE_PASS is enabled, video from the VR camera is displayed on the "VRcamera" UI component. This is to facilitate easier processing of the video input and a more robust user interface. 

The output camera assembly also contains the input canvas. This canvas is enabled when the user calls for an input with "sxr.InputSlider()" or "sxr.InputDropdown()". When enabled, the controllers gain laser pointers to click and drag the slider or make a selection on the dropbox. 

## VR Camera Assembly
![vr assembly](https://github.com/unity-sXR/ReadmeImages/blob/main/vrCameraAssembly.png)
The VR camera assembly contains the vr camera and representations of the left and right controllers. The model for controllers can be changed, but the naming scheme should remain the same or certain functions (like "sxr.MakeObjectGrabbable()") will not work properly. 

## sXR Backend
![back](https://github.com/unity-sXR/ReadmeImages/blob/main/sxrBackend.png)
SimpleXR relies (perhaps too heavily) on singletons for most of its functionality. Singletons are simply classes that can only have one active instance, with subsequent objects containing the same singleton being deleted. For the most part, users will not need to access sXR's backend, but some more advanced users may find some of the public fields advantageous for debugging. 

## Event System
![event](https://github.com/unity-sXR/ReadmeImages/blob/main/eventSystem.png)
The included event system can be modified by opening its prefab in 'Assets/sxr/Prefabs'. Here user's can specify certain actionmap action's for the available commands. The default event system is set up so both mouse/keyboard and VR controllers can be used to provide input.  