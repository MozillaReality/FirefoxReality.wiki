### Install
```
adb install /path/to/your.apk
```
### Uninstall
```
adb uninstall org.mozilla.vrbrowser
```
### Stop
```
adb shell am force-stop org.mozilla.vrbrowser
```
### Launch
```
adb shell am start -n org.mozilla.vrbrowser/.VRBrowserActivity
```
* **Loading a URL**

There are different ways Firefox Reality can be started loading a specific URL:
```
adb shell am start -a android.intent.action.VIEW -d "https://example.com" 
```
```
adb shell am start -a android.intent.action.VIEW -d "http://mozilla.org" org.mozilla.vrbrowser/.VRBrowserActivity
```
```
adb shell am start -n org.mozilla.vrbrowser/.VRBrowserActivity "https://example.com" 
```
```
adb shell am start -n org.mozilla.vrbrowser/.VRBrowserActivity -d "https://example.com" 
```
```
adb shell am start -n org.mozilla.vrbrowser/.VRBrowserActivity -e url "https://example.com" 
```
* **Overriding the homepage**
```
adb shell am start -n org.mozilla.vrbrowser/.VRBrowserActivity -e homepage "https://example.com"
```
* **Enabling E10s**
```
adb shell am start -n org.mozilla.vrbrowser/.VRBrowserActivity --ez e10s true
```
### Screen recording (Oculus Only)
* Screen recording settings
```
adb shell setprop debug.oculus.videoResolution 1440 && adb shell setprop 
```
* Start recording
```
adb shell setprop debug.oculus.enableVideoCapture 1
```
* Stop recording
```
adb shell setprop debug.oculus.enableVideoCapture 0
```
* Pull recorded videos
```
adb pull /sdcard/oculus/VideoShots/ ./
```
**Note**: You can also record videos on the Oculus Go by exiting to the system library, and from the Oculus tray menu (toggle with the Oculus button on the controller): Sharing > Record Video
### Screen capture (All platforms)
* Capture screen
```
adb shell screencap -p /sdcard/screencap.png
```
* Pull captured screenshot
```
adb pull /sdcard/screencap.png ./
```
