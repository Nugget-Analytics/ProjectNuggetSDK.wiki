# Project Nugget SDK
This page will help you learn how to setup and make your own custom maps for Project Nugget with the official modding SDK.

<p align="left">
  <img src="https://raw.githubusercontent.com/Nugget-Analytics/ProjectNuggetSDK/main/.github/teleporter.png" width="550">
</p>

## Notes

At this time, only custom maps can be created, however mod support is in the works!
Scripts do not save in maps either, so you can only make simple maps with no scripting until further support is added.

You can not have multiple SpawnPoint objects.

Every map's ExitButton must use the same red teleporter model that it has by default or it will not be approved.

Every map's ExitButton must be clear and accessible for ease to enter and leave maps.

Every map **MUST** have a barrier so you can not infinitely fall out of the map

Ensure that the objects you want the player to walk on has Mesh Collider (or whatever collider fits your mesh best)

## Setup
Now, we can start with the setup process.

1. Go to "Code" at the top of this repository and click "Download ZIP", extract the ZIP file.
2. Open the extracted folder in Unity 2022.3.45f1 and ensure you have the Android platform selected
3. Go to ``Assets/Scenes`` and open ``SDK.scene``.
4. Select "MapRoot" in the scene, on the Inspector you can change your map name and build the map whenever your ready.
5. Drag all your map objects under the "MapRoot" object, always make sure everything you want to have collisions has a "Mesh Collider" component, also ensure your SpawnPosition is correct and that your "ExitButton" teleporter is accessible.

**You can not rename "ExitButton" or "SpawnPosition" or change what the ExitButton model looks like**
**You can also move around the SpawnPosition to see how the player scale is compared to your map.**

## Building your map 
To build your map into a file for others to download and for submission, follow the steps below:
- In your hiearchy, select ``MapRoot``
- in the Inspector, assign ``MapName`` to what you want your map to show as in-game.
- Select build map, when done it will bring you to the path the file is in, you can then submit that in the discord to get added!

## Submission
You can submit maps for approval in our Discord which can be found on the main repository page.

To manually test before approval, follow the steps below:
- Ensure you built your map into a file
- Use SideQuest or some other tool to access your headset files
- Find ``Android/data/com.NuggetAnalytics.ProjectNuggetRevived/files/SDKMaps`` and drag your map there.
- When loading up the game and going to the **MAPS** category on the computer, you should see your map.

**Ensure that your map does not have a file extension.**

# Extras

## Lighting
You can add a Realtime light in the top left by clicking the **Plus** icon to open the GameObject dropdown.

- While in the GameObject dropdown, you can go to Light --> Point Light (or whatever you are trying to add)
- Ensure it is set to Realtime, and not Baked.
- In the Inspector, edit your light settings to how you prefer.

**Baking is not supported at this time, you can only use realtime lighting until then.**

## Exporting with ProBuilder
If your map uses ProBuilder, any component using a ProBuilder mesh will **NOT** be included in your map, you must export your model into a ``.asset`` in the ProBuilder window and use that instead.

To convert your mesh into a ``.asset``:
- Select the ProBuilder object you want to export in your Scene hierarchy.
- Go to the top menu and select Tools > ProBuilder > Export > Export Asset (or click the Export button on the ProBuilder toolbar and select Asset)
- Choose where you want it to save
- Turn on options like Include Children and Replace Source.

## Surface Values
You can customize certain things on a object with a collider such as velocity multipliers which makes the player jump higher on said object.
You can also change the Surface ID (override index) to change the audio that it plays when tapped, or make it slippery!

To do this, add an ``SurfaceOverride`` component to an object with a collider, from there you can edit the Surface ID and Velocity Multiplier however you'd like!
You can find the full list of Sound ID's [here](https://raw.githubusercontent.com/Nugget-Analytics/ProjectNuggetSDK/main/.github/soundids.txt)

**We do not recommend using a Velocity Multiplier higher then 5!**

## Object Triggers
You can create a cube with a ``BoxCollider`` with ``isTrigger == true``, assign component ``MapObjectTrigger`` to get a trigger!

Fill out the following fields in the inspector:
- ``pressedMaterial`` : The material when toggled on or pressed
- ``unpressedMaterial`` : The material when toggled off or unpressed
- ``meshRenderer`` : The mesh to apply the material change to

- ``objectsToEnable`` : The objects to enable when pressed / toggled on.
- ``objectsToDisable`` : The objects to disable when pressed / toggled off.
- ``toggleMode`` : If toggle is false, clicking the button will disable the ``objectsToDisable`` and enable the ``objectsToEnable``. If toggle is true then toggling it will enable the ``objectsToEnable`` and disable the ``objectsToDisable``, toggling again will flip it around.

## Creating text
When using text, you can use the Gorilla Tag "Utopium" font which is built into the project or whatever font you want.

If your text shows through walls, you can fix this by creating a new material using the texture of your font, and setting the material to use the ``TextMesh_URP`` shader.

## Creating instance prefabs
In this SDK, you can go in ``Assets/MapPrefabs`` and there will be prefabs you can drag into your map and use!

These 'instance prefabs' are pretty much just things from the actual game that work in your map, for example you can drag in a "GorillaGliderInstance" to add gliders to your map for players to fly with!

As of now, there is support for:
- Wind Tunnels
- Spawn Positions
- Exit Teleporters

**Instance prefabs can not be edited, the object you see in the SDK is only a preview of where it'll spawn in-game.**

**You can only scale, rotate, and position instance prefabs at this time.**