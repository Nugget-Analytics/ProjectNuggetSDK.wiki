# Project Nugget SDK
This page will help you learn how to setup and make your own custom maps for Project Nugget with the official modding SDK.

## Notes

At this time, only custom maps can be created, however mod support is in the works!
Scripts do not save in maps either, so you can only make simple maps with no scripting until further support is added.

SpawnPositions and ExitButtons can not be scaled, and they can not have multiple at this time.
Every map's ExitButton must use the same red teleporter model that it has by default or it will not be approved.
Every map's ExitButton must be clear and accessible for ease to enter and leave maps.

## Requirements
This is the requirements for the modding SDK, so you know what you need before we get started!

- A computer
- Unity 2022.3.45f1 with Android modules downloaded + OpenJDK

The modding SDK has only been tested on Windows 11, other operating systems may not work as expected.

## Setup
Now, we can start with the setup process.

1. Go to "Code" at the top of this repository and click "Download ZIP", extract the ZIP file.
2. Open the extracted folder in Unity 2022.3.45f1 and ensure you have the Android platform selected
3. Go to ``Scenes/`` and open ``SDK.scene``.
4. Select "MapRoot" in the scene, on the Inspector you can change your map name and build the map whenever your ready.
5. Drag all your map objects under the "MapRoot" object, always make sure everything you want to have collisions has a "Mesh Collider" component, also ensure your SpawnPosition is correct and that your "ExitButton" teleporter is accessible.

**You can not rename "ExitButton" or "SpawnPosition" or change what the models look like, also at this time you can not have multiple ExitButtons.**
**You can also move around the SpawnPosition to see how the player scale is compared to your map.**

## Functionality & Assets
You can drag in prefabs from the ``Assets/MapPrefabs`` like a Computer to put a working computer, wardrobe, mirror, and much more in your map!

In ``Assets/GorillaTag``, you can find models, textures and prefabs from Gorilla Tag, like for example you can put the slide model in your map, the forest map, or specific assets from specific maps! You can also just use your own models but with the Gorilla Tag textures.

## Submission
You can submit maps for approval here: {Placeholder, website soon}

To manually test before approval, follow the steps below:
- Ensure you built your map into a file
- Use SideQuest or some other tool to access your headset files
- Find ``Android/data/com.NuggetAnalytics.NuggetProjects/files/SDKMaps`` and drag your map there.
- When loading up the game and going to the **MAPS** category on the computer, you should see your map.

**When testing a map, you will be dragged to a private server that is not joinable, only can be joined by someone loading the same map file as you. Other players will follow these steps to join you in a unapproved map.**