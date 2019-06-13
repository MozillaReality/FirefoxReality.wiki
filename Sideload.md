# Sideloading

"Sideloading" is the term for loading an app onto your VR headset via a direct connection to another computer. It is an alternative to "downloading" the app from either an official app store or from a website.

## Where to get a build

* Firefox Reality can be found on GitHub: https://github.com/MozillaReality/FirefoxReality 
* Official releases are available here: https://github.com/MozillaReality/FirefoxReality/releases
* Download developer APKs here: https://github.com/MozillaReality/FirefoxReality#download-developer-apks-debug-builds 

## Enabling developer mode on your device

[Follow these instructions](Developer-workflow%3A-enabling-developer-mode-on-the-VR-device).

## Installing

The commands in this tutorial should be entered into your command-line terminal. On macOS, you can find Terminal window in `Applications` > `Utilities`. On Windows 10, choose the Search or Cortana button from the taskbar and type `cmd` and press enter.

### Install ADB

ADB, the Android Debug Bridge, is a command-line tool which allows you to perform a variety of different functions on your Android-based VR device remotely from your PC. We will be using its ability to install and uninstall apps. You can install ADB by [installing Android Studio](https://developer.android.com/studio), or alternately you can [install just the Android command-line tools](https://developer.android.com/studio#command-tools).

Once you have the tools installed, open the terminal, and type `adb help` to test if adb is installed and accessible to you.

> Alternately, on the mac, you can install ADB via the Homebrew package management system. From the Terminal:
> 1. Install Homebrew: `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
> 2. Install ADB using Homebrew: `brew cask install android-platform-tools`
> 3. Test if installation succeeded: `adb help`

> Troubleshooting
> 
> If you don’t see any devices listed in the output, turn off your VR headset, disconnect the USB, power your headset back on, reconnect the USB and then run the command again.
>
> Another reason you may not see device is if you skipped the enabling Developer Mode step listed above.
>
> If you see a device ID show up in the output with “unauthorized” behind it, put the headset on and look for a permission dialog onscreen.
>
> Once you see a device ID show up with “device” behind it, you are good to go and ready for the next step.

### Install Firefox Reality via adb

From the terminal:
```
adb install /path/to/your.apk
```
Replace `/path/to/your.apk` with the filesystem path of the FirefoxReality apk file your downloaded. For example, if you were on macOS and downloaded Firefox Reality to your Downloads folder, you could type:
```
adb install ~/Downloads/FirefoxReality-*.apk
```

## First run.
To run your app… put on your headset.

If using an Oculus Go, click on "Library" in the bottom menu bar and navigate to "Unknown Sources" (this menu item appears after you enable Developer Mode in the Oculus Go phone app). In case Unknown Sources is not visible for you, click the gear settings icon in the bottom right of the screen and change View to Developer Mode.

On HTC Vive Focus/Focus Plus devices, click on "Installed" in the home environment.

Find your app in the list, and click on it to run it.

## Uninstalling/re-installing

If you wish to remove the app, from the command-line:
```
adb uninstall org.mozilla.vrbrowser
```
After which you can reinstall a new/different version using the instructions above.

### Launching URLs

To launch the browser from command line and specify a URL:
```
adb shell am start -a android.intent.action.VIEW -d your.url.com org.mozilla.vrbrowser/.VRBrowserActivity
```

## Stopping the app.

To stop the app from the command line:
```
adb shell am force-stop org.mozilla.vrbrowser`
```

# Additional guides and resources

A detailed tutorial for this procedure on the Oculus Go is provided at https://headjack.io/tutorial/sideload-install-app-apk-oculus-go/

Windows users may wish to try Vysor, which allows sideloading of APKs with pro version. https://www.vysor.io/. You will have to install their recommended ADB drivers however, which are located here: https://adb.clockworkmod.com/


