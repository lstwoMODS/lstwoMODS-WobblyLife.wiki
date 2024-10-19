# Introduction

Custom items are game objects you can create yourself in unity and then spawn in game.
They work by creating your objects and then exporting them in asset bundles.
The asset bundles and assemblies are placed in a folder within the `Wobbly Life/CustomItems/` folder along side a `data.json` file.
You can have as many items in one asset bundle as you want.

> [!NOTE]
> Assemblies are only needed when custom scripts are made.

# Creating the project

To create custom items you need a unity project using version [2020.3.44f1](unityhub://2020.3.44f1/7f159b6136da) and [ThunderKit](https://github.com/PassivePicasso/ThunderKit). Set the project up as said in the ThunderKit Read Me. After that add the CustomItems.dll to your project.

# Creating the Item

1. Create a prefab of your Item (make sure all assets are added to your manifest or just the folder with all assets)
2. Add a Custom Item component and fill out the information including a GUID for the asset id (generate it using some website such as [this one](https://guidgenerator.com/))
3. If your Item has a rigidbody component add the Hawk Transform Sync component to make sure it works in multiplayer.
4. Build your asset bundle and assembly

# Getting it in game

1. In your `Wobbly Life/CustomItems/` folder create a new folder with any name.
3. Add your assembly and asset bundle
2. In there create a new `data.json` file and add this:
```json
{
    "assetPath": "<Asset bundle file name>",
    "assemblyPath": "<Assembly file name>"
}
```
4. Start Wobbly Life and spawn them in game