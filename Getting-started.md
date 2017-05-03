This article explains how to create a Beam interactive game project in Unity. A Beam Interactive game enables viewers to directly control the environment in and around streamers' broadcasts by interacting with the UI controls displayed.

1. Download the Beam SDK from the [Unity Asset Store](https://www.assetstore.unity3d.com/#!/content/88585)
2. To import the Beam SDK, open the Unity Editor and select: **Assets** > **Import Package** > **Custom Package**. Locate your downloaded SDK package, select the package, and click **Open**. Leave all the files checked and click **Import** as shown in the screenshot below

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-import-unity-package.png)

3. If the import process is successful, a Beam folder is created under **Assets** folder in your Unity project
4. Go to **Beam** > **Prefabs**, and drag the **BeamManager** prefab into your scene. We recommend making it as your first element in the scene

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-locate-prefab.png)

5. Open the **Beam** menu and select **Interactive Studio**
6. Create a new project and name it "HelloWorld". Then click **Save**

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-new-project.png)

7. Click the **Build** tab at the top of the **Interactive Studio Editor** as shown in the screenshot below

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-build-tab.png)

8. Add a new scene called "default". Next, add a new control. Make sure the control type is set to button (this is the default). Name the button "GiveHealth". This is the string is referenced in the game code

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-give-health-button.png)

9. Drop the button on the grid
10. Click **Save**
11. Go to the **Code** tab

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-code-tag.png)

12. Copy the **Project Version ID** to your clipboard
13. Open the **Beam** menu and select **Open Beam Editor**
14. Paste the **Version ID** from step 8 into the **Version ID** field in the **Beam Editor**
15. Click the following link from the **Code** tab to go to the **Developer Lab**

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-get-client-id-value.png)

16. Click the **Manage OAuth** button to enter the OAuth Clients page
17. Create a new OAuth client with the following information:
* Name: MyOAuthClient
* Website: http://beam.pro
* Hosts: *.beam.pro

18. Next, go to Unity and copy and past the **OAuth Client ID** into the **OAuth Client ID** field in the Beam Editor
19. Click the **Save project information** button
20. Create a new **GameObject** in the hierarchy window
21. Create a new script and name it HelloBeam.cs
22. Open the script and add the following call to Beam.GoInteractive() to the **Start** function

```
void Start() {
    Beam.GoInteractive();
}
```

Beam.GoInteractive() is the API method to connect to the Beam service.
23. Within the script's **Update** method, add a call to receive input from the button you've created in step 8.

```
void Update() {
   if (Beam.GetButton("GiveHealth")) {
       Debug.Log("Player health increased.");
   }
}
```

24. Click on the **Play** button in the Unity editor.
25. Follow the instructions and enter the displayed code at [http://beam.pro/go](http://beam.pro/go).
26. Open a web browser and go to your Beam channel: http://beam.pro/<your channel name>.
27. Click on the **Give Health** button.
28. If you have the Unity console open, you'll see "Player health increased." printed on the console.