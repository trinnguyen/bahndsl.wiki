# Creating a Splash Image
We assume that you already have a splash image with 500 * 330 pixel dimensions.

1. Convert the splash image into a 24-bit BMP file. Windows is very sensitive to the formatting of the BMP file! The BMP must be saved without colour space information in order for it to be loaded and the colours to be displayed correctly. See [updating branding](https://wiki.eclipse.org/Platform-releng/Updating_Branding#Splash_screen).

2. Put the splash image into `/src/de.uniba.swt.dsl.product/`

3. Make the Bahn IDE project aware of the splash image. Add the following location detail to [BahnIDE.product](https://github.com/trinnguyen/bahndsl/blob/master/src/de.uniba.swt.dsl.product.rcp/BahnIDE.product):
```xml
<product>
  <splash location="de.uniba.swt.dsl.product"/>
</product>
```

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

3. Put the icon set into `/src/de.uniba.swt.dsl.product/icons/`

4. Make the Bahn IDE project aware of the icons. Add the following icon details to [BahnIDE.product](https://github.com/trinnguyen/bahndsl/blob/master/src/de.uniba.swt.dsl.product.rcp/BahnIDE.product):
```xml
<product>
  <launcher name="Bahn IDE">
    <macosx icon="de.uniba.swt.dsl.product/icons/icons.icns"/>
  </launcher>
</product>
```

## Windows
1. Create the following versions of the icon filenames with the exact resolutions and bit depth. Windows is very sensitive to the formatting of the BMP file! Use a tool such as https://redketchup.io/icon-converter.
  * icon-256.bmp: 256x256, 32 bit (RGB / Alpha Channel)
  * icon-48.bmp: 48x48, 32 bit (RGB / Alpha Channel)
  * icon-32.bmp: 32x32, 32 bit (RGB / Alpha Channel)
  * icon-16.bmp: 16x16, 32 bit (RGB / Alpha Channel)
  * icon-48i.bmp: 48x48, 8 bit (256 colours)
  * icon-32i.bmp: 32x32, 8 bit (256 colours)
  * icon-16i.bmp: 16x16, 8 bit (256 colours)

2. Put the icon files into `/src/de.uniba.swt.dsl.product/icons/`

3. Make the Bahn IDE project aware of the icons. Add the following icon details to [BahnIDE.product](https://github.com/trinnguyen/bahndsl/blob/master/src/de.uniba.swt.dsl.product.rcp/BahnIDE.product):
```xml
<product>
  <launcher name="Bahn IDE">
    <win useIco="true">
      <bmp winSmallHigh="de.uniba.swt.dsl.product/icons/icon-16.bmp"
           winSmallLow="de.uniba.swt.dsl.product/icons/icon-16i.bmp"
           winMediumHigh="de.uniba.swt.dsl.product/icons/icon-32.bmp"
           winMediumLow="de.uniba.swt.dsl.product/icons/icon-32i.bmp"
           winLargeHigh="de.uniba.swt.dsl.product/icons/icon-48.bmp"
           winLargeLow="de.uniba.swt.dsl.product/icons/icon-48i.bmp"
           winExtraLargeHigh="de.uniba.swt.dsl.product/icons/icon-256.bmp"/>
    </win>
  </launcher>
</product>
```

# Creating a Window Icon
1. Use the Launcher icons to create PNG files with the following resolutions:
* 16x16
* 32x32
* 48x48
* 64x64
* 128x128
* 256x256

2. Put the icons into `/src/de.uniba.swt.dsl.product/icons/`

3. Make the Bahn IDE project aware of the icons. Add the following icon details to [plugin.xml](https://github.com/trinnguyen/bahndsl/blob/9aa81897aae0d9da9231933122153ea52121c8d2/src/de.uniba.swt.dsl.product/plugin.xml):
```xml
<plugin>
  <extension>
    <product>
      <property
        name="windowImages"
        value="icons/icon-16.png,icons/icon-32.png,icons/icon-48.png,icons/icon-64.png,icons/icon-128.png,icons/icon-256.png">
      </property>
    </product>
  </extension>
</plugin>
```