# Creating a Splash Screen
We assume that you already have a splash screen image with 500 * 330 pixel dimensions.


# Creating a Launcher Icon
We assume that you already have a high resolution icon image with square dimensions.

## macOS
1. Create a folder called `icons.iconset` with the following icon resolutions and filenames:
```
icon_16x16.png
icon_16x16@2x.png
icon_32x32.png
icon_32x32@2x.png
icon_128x128.png
icon_128x128@2x.png
icon_256x256.png
icon_256x256@2x.png
icon_512x512.png
icon_512x512@2x.png
```

2. Convert the folder into an icns file with the following command:
```
iconutil --convert icns icons.iconset
```

3. Make the Bahn IDE project aware of the icons:
