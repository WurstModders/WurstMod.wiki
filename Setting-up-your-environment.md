### Overview
In this guide you will:
- Install Unity
- Create and setup the project
- Export the included debug map to verify everything is working

## Installing Unity
1. H3VR runs on the Unity Engine, version 5.6.3p4. To create maps compatible with the game, you must also use this same version.  
1. You can download it [on the Unity3D website](https://unity3d.com/unity/qa/patch-releases/5.6.3p4), select the Unity Editor Download Assistant.  
1. Once it has downloaded go ahead and run the installer. If you are unsure what options to use, leave them all at their defaults.  
1. Now you have Unity installed, you can open the Editor. (**NOTE**: The first time you open this version of Unity, you cannot launch it through Unity Hub. After you register your license you can then use Hub as normal)
1. Unity will ask you for your license. If you don't have one, they are free for personal use.
1. Now you should be ready to move on to the next step.

## Creating the project
1. With Unity open on the projects screen, create a new project. Make sure you have 3D selected, and set the name and location to whatever you'd like. (You can also disable Analytics, but this doesn't make a difference)
1. While you're waiting for the Editor to open, visit the [releases] page and downloaded the latest `WurstModWorkbench.unitypackage` and `TagManager.asset`
1. Once the Unity Editor is opened, on the menu bar go to Assets > Import Package > Custom Package... and then select the workbench file you just downloaded and import everything.
1. In your project folder, replace the `ProjectSettings/TagManager.asset` file when the one you downloaded.
1. You can not move on to the next step

## Exporting
1. In the project window at the bottom of the editor, navigate into the Scenes folder and open one of the debug scenes.
1. Exporting maps is pretty simple, in the menu bar, select Wurst Mod > Export Window.
1. In the newly opened export window, click the export scene button.  
This will check your scene, ensuring everything is valid for the gamemode you have selected and then export your scene to the `AssetBundles/` folder in your Unity project. The last step is adding your level as a Deli mod asset so it can be loaded in-game