### What are metaproperties?   
Metaproperties allow you to set values on interactive controls that aren't hard-coded into your game. This means you can update those values quickly, without resubmitting your game to the store. For example, let's say you have a button that gives health to the player, but you aren't sure how much health you want to give. You release your game and find out that this button is making the game too easy for streamers. You can create a meta-property on your Give Health button that specifies how much health to give. Then you can change that value anytime without having to rebuild or resubmit your game.

### How to create metaproperties in Interactive Studio    
1. Go to Interactive Studio and create a new project.
2. Name the project "Metaproperties Test" and set the game to "Other".
3. Add a new button control. 
   a. Set the Text property to "MyButton".
   b. Scroll down the to the Meta Properties section and click the Add Property button.
4. In the Create Meta Property dialog, use the following values:
   a. Name: "Speed"
   b. Type: Number
   c. Value: 1
5. Click **Save** on the dialog.
6. Click **Save** on the project.
7. In Unity, make sure you have the InteractivityManager prefab added to your scene and link the project you just created in Interactive Studio with your Unity game. For more information read [Getting Started](https://github.com/mixer/interactive-unity-plugin/wiki/Getting-started).
8. Put an empty GameObject in your scene.
9. Add a C# script file named 'MetaPropertiesTest.cs'.
Paste the following code into the file:

```   
using UnityEngine;

public class MetaPropertiesTest : MonoBehaviour {

    private float speed;

	// Use this for initialization
	void Start () {
        MixerInteractive.OnGoInteractive += OnGoInteractive;
        MixerInteractive.GoInteractive();
	}

    private void OnGoInteractive(object sender, Microsoft.Mixer.InteractiveEventArgs e)
    {
        speed = System.Convert.ToSingle(MixerInteractive.GetControl("MyButton").MetaProperties["Speed"]);
    }

    // Update is called once per frame
    void Update () {
		
	}
}
```   
10. Press play in the Unity editor.
11. You will see a button appear on your channel page and if you set a breakpoint on the following line:
```    
speed = System.Convert.ToSingle(MixerInteractive.GetControl("MyButton").MetaProperties["Speed"]);
```    
You will see the value of speed is 1, which was the value you set in Interactive Studio.

Metaproperties are powerful because after you have released your game, you can go to Interactive Studio and change the value of Speed from 1 to 2 and your game will get the value of 2 without you having to rebuild your game or resubmit it to the store.