This article explains how to create a Beam interactive game project in Unity. A Beam Interactive game enables viewers to directly control the environment in and around streamers' broadcasts by interacting with the UI controls displayed.

1. Download the Beam SDK from the [Unity Asset Store](https://www.assetstore.unity3d.com/#!/content/88585).
2. To import the Beam SDK, open the Unity Editor and select: **Assets** > **Import Package** > **Custom Package**. Locate your downloaded SDK package, select the package, and click **Open**. Leave all the files checked and click **Import** as shown in the screenshot below:

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-import-unity-package.png)

3. If the import process is successful, a Beam folder will be created under the **Assets** folder in your Unity project.
4. In the Unity editor, go to **Beam** > **Prefabs**, and drag the **BeamManager** prefab into your scene. We recommend that this prefab be the first asset you add into the scene.

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-locate-prefab.png)

5. Open the **Beam** menu and select **Interactive Studio**.
6. Create a new project and name it "HelloWorld". Then click **Save**.

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-new-project.png)

7. Click the **Build** tab at the top of the **Interactive Studio Editor** as shown in the screenshot below:

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-build-tab.png)

8. Add a new scene called "default".
9. Add a new control. Make sure the control type is set to button (this is the default). Name the button "GiveHealth". This is the string is referenced in the game code.

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-give-health-button.png)

10. Drop the button on the grid.
11. Click **Save**.
12. Go to the **Code** tab at the top of the **Interactive Studio Editor**.

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-code-tag.png)

13. Copy the **Project Version ID** to your clipboard.
14. Open the **Beam** menu and select **Open Beam Editor**.
15. Paste the **Version ID** from the earlier step into the **Version ID** field of the **Beam Editor**.
16. Go back to the **Code** tab at the top of the **Interactive Studio Editor** and click on the go to **Developer Lab** link.

![](https://github.com/WatchBeam/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-get-client-id-value.png)

17. In Developer Lab, click the **Manage OAuth** button to go to the OAuth Clients page.
18. Create a new OAuth client with the following information:
* Name: MyOAuthClient
* Website: http://beam.pro
* Hosts: *.beam.pro

19. Go back to Unity editor and copy and past the **OAuth Client ID** into the **OAuth Client ID** field in the **Beam Editor**.
20. Click the **Save project information** button.
21. Create a new **GameObject** in the hierarchy window.
22. Create a new script and name it HelloBeam.cs.
23. Open the newly created HelloBeam.cs script. Add **Beam.GoInteractive()** to the **Start** function as shown below. **Beam.GoInteractive** is the API method to connect to the Beam service.

```
void Start() {
    Beam.GoInteractive();
}
```

24. Go to the **Update** function and add a call to receive input from the "GiveHealth" button you've created earlier.

```
void Update() {
   if (Beam.GetButton("GiveHealth")) {
       Debug.Log("Player health increased.");
   }
}
```

25. To test your set up, click on the **Play** button in the Unity editor.
26. Follow the instructions and enter the displayed code at [http://beam.pro/go](http://beam.pro/go).
27. Open a web browser and go to your Beam channel: http://beam.pro/<your channel name>.
28. Click on the "GiveHealth" button.
29. If you have the Unity console open, you'll see "Player health increased." printed on the console.