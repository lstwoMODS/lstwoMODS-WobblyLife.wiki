# Introduction

Custom items are game objects you can create yourself in unity and then spawn in game.
They work by creating your objects and then exporting them in asset bundles.
The asset bundles and assemblies are placed in a folder within the `Wobbly Life/CustomItems/` folder along side a `data.json` file.

> [!NOTE]
> Assemblies are only needed when custom scripts are made.

# Creating the project

To create custom items you need a unity project using version [2020.3.44f1](unityhub://2020.3.44f1/7f159b6136da) and [ThunderKit](https://github.com/PassivePicasso/ThunderKit). To set up your project follow these steps:

1. Create your unity project (use the 3D template)
2. Go into the package manager (Window > Package Manager), click on the plus and select **"Add package from git url"**
3. There type in: `https://github.com/PassivePicasso/ThunderKit.git#<newest version>` replacing the `<newest version>` with the newest version number (eg. 9.0.1)
4. In the **"ThunderKit Settings"** click browse under **"Game Executable"** and select the **"Wobbly Life.exe"** file
5. Click Import
6. Create a Pipeline and Manifest by right clicking the project window and choosing ThunderKit > Manfiest and Thunderkit > Pipeline
7. In the manifest file fill out the manifest identity with your information and add `<ManifestPluginStaging>` to the Staging Paths
8. Add a **Manifest Datum** and choose **Asset Bundle Definition**.
9. There type in your unique asset bundle name and add all your assets to the asset list.
10. If you want to have custom scripts: Add another **Manifest Datum** and select **Assembly Definition**
11. Add `<ManifestPluginStaging>` to the Staging Paths again
12. Then add your assembly definition

#