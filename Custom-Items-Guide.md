# Introduction

Custom items are game objects you can create yourself in unity and then spawn in game.
They work by creating your objects and then exporting them in asset bundles.
The asset bundles and assemblies are placed in a folder within the `Wobbly Life/CustomItems/` folder along side a `data.json` file.
You can have as many items in one asset bundle as you want.

> [!NOTE]
> Assemblies are only needed when custom scripts are made.

# Creating Custom Items

## Creating the project

To create custom items you need a unity project using version [2020.3.44f1](unityhub://2020.3.44f1/7f159b6136da) and [ThunderKit](https://github.com/PassivePicasso/ThunderKit). Set the project up as said in the ThunderKit Read Me. After that add the CustomItems.dll to your project.

## Creating the Item

1. Create a prefab of your Item (make sure all assets are added to your manifest or just the folder with all assets)
2. Add a Custom Item component and fill out the information including a GUID for the asset id (generate it using some website such as [this one](https://guidgenerator.com/))
3. If your Item has a rigidbody component add the World Dynamic Object component.
4. Build your asset bundle and assembly

## Getting it in game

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

# Installing Already made Custom Items

> [!WARNING]
> Custom Items can run basically any code so be careful with where you download them from. You can download ones from my [discord server](https://discord.gg/cKWcxccQXU) in the [Custom Items forum channel](https://discord.com/channels/1289197723517587527/1296945519012089917)! Posts with the `✅Verified` tag are verified by me to be safe

**1. Get the item folder**

If the item was uploaded as a zip file extract it and make sure there is no subfolder in between the extracted folder and the `data.json` file. If so use the folder that **directly** contains the `data.json` file!

**2. Copy / Drag the folder into your Custom Items folder**

The folder should be located at `<Wobbly Life folder>/CustomItems/`. If not create a new folder there called **exactly** `CustomItems` and put the folder into there!

If you've done this correctly it should look like this:
```
<Wobbly Life folder>/
  CustomItems/
    <Custom Item folder>
      data.json
      ...
```

**3. Start / Restart the game**

If you've done everything correctly you should have the Custom Item in the `Custom Items` tab!