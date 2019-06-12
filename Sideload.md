## Sideloading APK onto Oculus Go instructions

Based on: https://headjack.io/tutorial/sideload-install-app-apk-oculus-go/
Instructions created using Mac, Windows instructions may be slightly different.

Windows users may wish to try Vysor, which allows sideloading of APKs with pro version. https://www.vysor.io/. You will have to install their recommended ADB drivers however, which are located here: https://adb.clockworkmod.com/

### Where to get a build

* Firefox Reality can be found on GitHub: https://github.com/MozillaReality/FirefoxReality 
* Official releases are available here: https://github.com/MozillaReality/FirefoxReality/releases
* Download developer APKs here: https://github.com/MozillaReality/FirefoxReality#download-developer-apks-debug-builds 

### Enabling developer mode on your device

#### Oculus Go

Enable Developer Mode via Oculus Application on your phone. This is the same phone that you used to initially set up the Oculus Go with. _Mozilla employees can click through the agreement (we have signed NDA that supersedes)._

![Oculus Go - Enabling developer mode - step 1](images/oc-go-dev-1.jpg)
![Oculus Go - Enabling developer mode - step 2](images/oc-go-dev-2.jpg)
![Oculus Go - Enabling developer mode - step 3](images/oc-go-dev-3.jpg)

(Detailed instructions https://headjack.io/tutorial/sideload-install-app-apk-oculus-go/)

#### HTC Vive Focus

Enable Developer Mode via the Settings Application in your device.
1. From the home screen, navigate to settings and then through to "More settings", so that the settings app launches.
2. Scroll down to "About device" and click on it.
3. Click on the row labelled "Build number" 10 times to enable developer mode.

![HTC Vive Focus Plus - Enabling developer mode - step 1](images/htc-fp-dev-1.jpg)
![HTC Vive Focus Plus - Enabling developer mode - step 1](images/htc-fp-dev-2.jpg)

### Installing

#### Install `adb`

Detail at https://headjack.io/tutorial/sideload-install-app-apk-oculus-go/

_On macOS, you can find Terminal window in `Applications` > `Utilities`._

Once you have Terminal opened, enter installation commands 
(cut and paste courier font text into Terminal window and hit enter for each).

(Note that the following ADB installation steps are for macOS; Windows instructions can be found in the URL above.)

Step 1: Install Homebrew
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Step 2: Install ADB using Homebrew
```
brew cask install android-platform-tools
```

Step 3: Test if installation succeeded
```
adb help
```
#### Use `adb` to install the apk via USB

After you successfully installed ADB, you are now ready to install your APKs.

Step 1: Connect your Oculus Go to your computer using a USB cable

Step 2: Check if ADB recognizes the device
```
adb devices
```

> Troubleshooting
> 
> If you don’t see any devices listed in the output, turn off your Go, disconnect the USB, power your Go back on, reconnect the USB and then run the command again.
>
> Another reason you may not see device is if you skipped the enabling Developer Mode step listed above.
>
> If you see a device ID show up in the output with “unauthorized” behind it, put your Oculus Go on and give permission.
>
> If you see a device ID show up with “device” behind it, you are good to go and ready for the next step.

Step 3: Run the installation command:
```
adb install /path/to/your.apk
```
Assuming you stored the downloaded files in the `Downloads` folder of your macOS, the correct installation command + path is:
```
adb install -r ./Downloads/FirefoxRealityOculus_new_ui.apk
```
To run your app… put on your Oculus Go.

Click on Library in the bottom menu bar and navigate to Unknown Sources (this menu item appears after you enable Developer Mode in the Oculus Go phone app).

In case Unknown Sources is not visible for you, click the gear settings icon in the bottom right of the screen and change View to Developer Mode.

Find your app in the list, and click on it to run it.

### Reinstalling

If you wish to remove the app and install a new version, run:
```
adb uninstall org.mozilla.vrbrowser
```
After which you can reinstall a new/different version using the instructions above.

### Launching URLs

To launch browser from command line and specify a URL:
```
adb shell am start -a android.intent.action.VIEW -d your.url.com org.mozilla.vrbrowser/.VRBrowserActivity
```
###

### Stopping the app.

To stop the app from the command line:
`adb shell am force-stop org.mozilla.vrbrowser`

### Recording videos

To start the Oculus recorder:
```
adb shell setprop debug.oculus.enableVideoCapture 1
```
A red dot will appear in the HMD while recording.

To stop the recorder:
```
adb shell setprop debug.oculus.enableVideoCapture 0
```

Files will be stored on device in `/sdcard/oculus/VideoShots/`.

The ones from FxR will be of the format: `org.mozilla.vrbrowser-<date>-<time>.mp4`

To see the list:
```
adb ls /sdcard/oculus/VideoShots/
```

To get them off of device:
```
adb pull /sdcard/oculus/VideoShots/org.mozilla.vrbrowser-<date>-<time>.mp4
```
The file will be saved to the same directory you ran the `adb pull` command from.
