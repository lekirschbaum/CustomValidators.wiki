# ValueValidators
ValueValidators target all values of the specified type, regardless of where they are used. They are great if you want to validate non-unity objects, such as strings, structs, or classes. Let's go trough an example to see how they work.

## Table Of Contents
- [Texture2D Validator](https://github.com/lekirschbaum/CustomValidators/wiki/RootObjectValidators#animationvalidator)
- [Camera.main Validator](https://github.com/lekirschbaum/CustomValidators/wiki/RootObjectValidators#animatorvalidator)

## Texture2D Validator
### How Does This Validator Work?
The Texture2D Validator checks all assets of type `Texture2D`. Currently it checks if the Sprite Mesh Type of the Texture2D asset is `Full-Rect`.
If so, the fix changes the Sprite Mesh Type from Full-Rect to `Tight` and reimports the asset.
### Why Does This Improve Performance?
If the Mesh Type is `Full-Rect`, Unity will render the sprite as a full quad with transparent regions.
Using the Mesh Type `Tight` will eliminate the transparent regions thus you render fewer pixel.
To use this the image type must be set to `Simple` and the `Use sprite mesh` toggle must be enabled, which is covered by the [Image Validator](https://github.com/lekirschbaum/CustomValidators/wiki/RootObjectValidators#imagevalidator).

> For more information about Sprite Mesh Types click [here](https://thegamedev.guru/unity-gpu-performance/sprites-full-rect-or-tight/).