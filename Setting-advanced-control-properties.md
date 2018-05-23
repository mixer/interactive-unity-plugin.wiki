Not every control property has an API, in Unity, or you might have a custom control that you created.

There is a way to generically set properties from the SDK.

1. Using an enum
For the values we know about, we have an InteractiveControlProperty enumeration that includes the known set of properties. 

Note: Not all controls have each property. For instance, a textbox control doesn't have a background image.

```    
        MixerInteractive.GetControl("MyButton").SetProperty(InteractiveControlProperty.BackgroundImage, "http://myimage.png");
```    

2. Passing the string name of the property
You can also pass the string name of the property and this will do the same thing as the above method.

```   
        MixerInteractive.GetControl("MyButton").SetProperty("backgroundColor", "http://myimage.png");
```

    