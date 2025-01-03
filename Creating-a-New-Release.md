# Update version number

* Update `getVersion()`
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl/src/de/uniba/swt/dsl/generator/Main.java
* Update `version` and copyright
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.product/plugin.xml
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.product.rcp/BahnIDE.product
* Update `version`
  * https://github.com/trinnguyen/bahndsl/blob/master/src/build.gradle
* Update `Bundle-Version`
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl/META-INF/MANIFEST.MF
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.ide/META-INF/MANIFEST.MF
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.ui/META-INF/MANIFEST.MF
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.product/META-INF/MANIFEST.MF
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.tests/META-INF/MANIFEST.MF
* Update `<version>`
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl/pom.xml
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.ide/pom.xml
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.ui/pom.xml
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.product/pom.xml
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.product.rcp/pom.xml
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.target/pom.xml
  * https://github.com/trinnguyen/bahndsl/tree/master/src/de.uniba.swt.dsl.tests/pom.xml
  * https://github.com/trinnguyen/bahndsl/tree/master/src/pom.xml
* Update version in [README.md](https://github.com/trinnguyen/bahndsl/blob/master/README.md)
* Update splash image
  * https://github.com/trinnguyen/bahndsl/blob/master/src/de.uniba.swt.dsl.product/splash.pptx
  * [Regenerate BMP](https://github.com/trinnguyen/bahndsl/wiki/Updating-Splash-Image-and-Launcher-Icon#creating-a-splash-image)

# Publish a new release

1. Go to the [Releases](https://github.com/trinnguyen/bahndsl/releases) page.
2. Click on the `Draft a new release` button.
3. Create a new tag based on the new version number, e.g., `v1.0.6`.
4. Click on the `Generate release notes` button. You can add extra details to the generated release notes.
5. Attach the following binaries: Bahn (language) server, Bahn compiler, and Bahn IDEs.
5. Click on the `Publish release` button to create the new release.
6. Check that all links to the latest release are correct.