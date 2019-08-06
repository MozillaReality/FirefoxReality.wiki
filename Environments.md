You may want to iterate rapidly with customizing the environment in Firefox Reality. In order to do so, you will need one developer tool (`adb`) and to change a few settings.

# Install `adb` and put the device into Developer Mode

Please follow the instructions [here](https://headjack.io/tutorial/sideload-install-app-apk-oculus-go/) for enabling Developer Mode on the Oculus Go.

# Enabling custom environments

Launch Firefox Reality. In the **Settings** panel, select **Developer Options**, and turn on **Enable Environment Override**.

# Uploading a new environment

As long as **Enable Environment Override** is enabled, Firefox Reality will look in the `/storage/emulated/0/Android/data/org.mozilla.vrbrowser.dev/files/skybox` directory for `.jpg` or `.ktx` files. ([PNG support](https://github.com/MozillaReality/FirefoxReality/issues/877) will be supported soon.)

Environments should be produced in a [cubemap format](https://www.reddit.com/r/oculus/comments/9g8not/firefox_reality_10_rc_is_available/e64h7bv). There is an **[example in-tree](https://github.com/MozillaReality/FirefoxReality/tree/ce93750dd997283daa86c7a63f92361e36b5df04/app/src/main/assets/cubemap)**.

You will then push that directory to the appropriate place on the device using `adb`. An example of pushing the `space` skybox from the above directory is below:

```
[larsberg@Valkyrie cubemap]$ adb push space/ /storage/emulated/0/Android/data/org.mozilla.vrbrowser.dev/files/skybox
space/: 6 files pushed. 20.1 MB/s (2796814 bytes in 0.132s)
[larsberg@Valkyrie cubemap]$ 
```

Or for quick testing:

```
FXR_SKYBOX_DIRECTORY=~/Downloads/skybox/ && \
        adb shell rm -rf /storage/emulated/0/Android/data/org.mozilla.vrbrowser.dev/files/skybox && \                       
        adb push $FXR_SKYBOX_DIRECTORY /storage/emulated/0/Android/data/org.mozilla.vrbrowser.dev/files/skybox && \
        adb shell ls /storage/emulated/0/Android/data/org.mozilla.vrbrowser.dev/files/skybox
```

# Restart the browser

The environment will not be reloaded. Press the Home button on your controller to return to the home screen. When it asks, quit Firefox Reality. Re-launch from the Library and you should see your new environment!

