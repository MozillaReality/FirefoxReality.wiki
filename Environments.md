You may want to iterate rapidly with customizing the environment in Firefox Reality. In order to do so, you will need one developer tool (`adb`) and to change a few settings.

# Install adb and put the device into developer mode

Please follow the instructions [[here]](https://headjack.io/tutorial/sideload-install-app-apk-oculus-go/) for the Oculus Go.

# Enabling custom environments

Launch Firefox Reality. In the settings panel there is a developer option, "Enable Environment Override." Turn this option on.

# Uploading a new environment

Environments should be produced in a cubemap format. There is an [[example in-tree]](https://github.com/MozillaReality/FirefoxReality/tree/ce93750dd997283daa86c7a63f92361e36b5df04/app/src/main/assets/cubemap).

You will then push that directory to the appropriate place on the device using adb. An example of pushing the `space` skybox from the above directory is below:
```
[larsberg@Valkyrie cubemap]$ adb push space/ /sdcard/Android/data/org.mozilla.vrbrowser/files/skybox
space/: 6 files pushed. 20.1 MB/s (2796814 bytes in 0.132s)
[larsberg@Valkyrie cubemap]$ 
```

# Restart the browser

The environment will not be reloaded. Press the Home button on your controller to return to the home screen. When it asks, quit Firefox Reality. Re-launch from the Library and you should see your new environment!

