# Project Nugget SDK
This page will help you learn how to setup and make your own custom maps for Project Nugget with the official modding SDK.

<p align="left">
  <img src="https://raw.githubusercontent.com/Nugget-Analytics/ProjectNuggetSDK/main/.github/teleporter.png" width="550">
</p>

## Notes

At this time, only custom maps can be created, however mod support is in the works!
Scripts do not save in maps either, so you can only make simple maps with no scripting until further support is added.

SpawnPositions and ExitButtons can not be scaled, and they can not have multiple at this time.

Every map's ExitButton must use the same red teleporter model that it has by default or it will not be approved.

Every map's ExitButton must be clear and accessible for ease to enter and leave maps.

Ensure that the objects you want the player to walk on has Mesh Collider (or whatever collider fits your mesh best)

## Setup
Now, we can start with the setup process.

1. Go to "Code" at the top of this repository and click "Download ZIP", extract the ZIP file.
2. Open the extracted folder in Unity 2022.3.45f1 and ensure you have the Android platform selected
3. Go to ``Assets/Scenes`` and open ``SDK.scene``.
4. Select "MapRoot" in the scene, on the Inspector you can change your map name and build the map whenever your ready.
5. Drag all your map objects under the "MapRoot" object, always make sure everything you want to have collisions has a "Mesh Collider" component, also ensure your SpawnPosition is correct and that your "ExitButton" teleporter is accessible.

**You can not rename "ExitButton" or "SpawnPosition" or change what the models look like, also at this time you can not have multiple ExitButtons.**
**You can also move around the SpawnPosition to see how the player scale is compared to your map.**

## Submission
You can submit maps for approval in our Discord which can be found on the main repository page.

To manually test before approval, follow the steps below:
- Ensure you built your map into a file
- Use SideQuest or some other tool to access your headset files
- Find ``Android/data/com.NuggetAnalytics.NuggetProjects/files/SDKMaps`` and drag your map there.
- When loading up the game and going to the **MAPS** category on the computer, you should see your map.

**When testing a map, you will be dragged to a private server that is not joinable, only can be joined by someone loading the same map file as you. Other players will follow these steps to join you in a unapproved map.**