[Other standalone headsets](https://github.com/mozillareality/firefoxreality#setup-instructions) are supported, but for practical purposes this page recommends using the popular standalone [Oculus Go](https://www.oculus.com/go/) VR headset for affordable testing and debugging with Firefox Reality.


## Install

For testing: Install [_Firefox Reality_](https://www.oculus.com/experiences/go/2208418715853974/) on your [Oculus Go](https://www.oculus.com/go/) headset.

1. Grab yourself an [Oculus Go](https://www.oculus.com/go/) headset (the $199 USD 32-GB model is sufficient).

2. Install the [**_Oculus_ mobile companion app**](https://www.oculus.com/setup/) by visiting **[oculus.com/setup](https://www.oculus.com/setup/)** in a web browser on your iOS or Android device.

3. [**Download** and **install** _Firefox Reality_](https://github.com/MozillaReality/FirefoxReality/wiki#download) on your VR headset.
    
4. **Launch** _Firefox Reality_. (For the Oculus Go, your **Library** is accessible from the bottom Oculus-system tray menu.)


## Remote Debugging

For debugging: Set up your headset and PC for _Developer Mode_ and USB _Remote Debugging_.

1. Press the **gear icon** in the bottom of the tray to open the browser **Settings**.
    
    ![open Settings from Firefox Reality’s tray](https://user-images.githubusercontent.com/203725/51964321-ffbf7d80-241a-11e9-9290-814d9b296ba8.png)
    
2. Press **Developer Options**.
    
    ![select Developer Options](https://user-images.githubusercontent.com/203725/51964331-0c43d600-241b-11e9-9230-60486fd7dcce.png)
    
3. Press the toggles to turn *On* the settings for **`Enable Remote Debugging`** and **`Redirect Remote Debugging`**.
    
    ![Developer Options - default](https://user-images.githubusercontent.com/203725/51964341-0fd75d00-241b-11e9-8944-a381f2489b0c.png)
    
    ![Developer Options - enabled](https://user-images.githubusercontent.com/203725/51964344-12d24d80-241b-11e9-9994-02cbb365f988.png)
    
4. Put your Oculus Go in [**Developer Mode**](https://developer.oculus.com/documentation/mobilesdk/latest/concepts/mobile-device-setup-go/) ([watch video](https://www.youtube.com/watch?v=tQQDyC2I0R0)).
    1. Launch the [**_Oculus_ mobile companion app**](https://www.oculus.com/setup/) installed on your iOS/Android device.
    2. Open *Settings*, and press the button for your **Oculus Go** headset.
    3. Tap on **More Settings**.
    4. Tap on **Developer Mode** to open the Developer Settings.
    5. Tap on the toggle to enable **Developer Mode**.

5. Download and install the [Android Developer Bridge (**`adb`**)](https://developer.oculus.com/documentation/mobilesdk/latest/concepts/mobile-adb/) ([read instructions](https://www.reddit.com/r/OculusGo/wiki/sideloading#wiki_adb_.28android_debug_bridge.29)) on your PC, plug in your Oculus Go with a micro-USB cable to your PC’s USB port.

6. From your PC, open the command-line **Terminal**, and if everything is successfully set up, you will see your headset listed when you run this command:
    
    ```
    adb devices
    ```

7. Install **desktop [Firefox](https://www.mozilla.org/en-US/firefox/new/)** on your PC, and launch it.

### WebIDE

Remote Debugging with Firefox desktop’s **WebIDE**.

> **Note:** In future releases of desktop Firefox, the **[WebIDE](https://developer.mozilla.org/en-US/docs/Tools/WebIDE) will be discontinued** and replaced with new **_Debugging_** tools provided by `about:debugging`.

1. From desktop Firefox, open the **WebIDE** from the application menu: **Tools > Web Developer > WebIDE**.

2. Press the button for **Install the ADB Helper add-on**.

3. When your Oculus Go is connected to your PC via **USB** and Firefox Reality is opened, you can launch the **WebIDE**. On the right sidebar, under the **USB Devices** section, press the button for **Firefox Custom on Android (Pacific)**.
    
    ![screenshot of Firefox’s WebIDE](https://user-images.githubusercontent.com/203725/51966405-44e6ae00-2421-11e9-99a6-4a5cca6b3809.png)

    > **Tip:** If your headset is not detected, try closing and reopening the **WebIDE**: **Tools > Web Developer > WebIDE**.
    
### `about:debugging`

Remote Debugging with Firefox desktop’s new _Debugging_ tools.

> **Note:** In future releases of desktop Firefox, the **[WebIDE](https://developer.mozilla.org/en-US/docs/Tools/WebIDE) will be discontinued** and replaced with new **_Debugging_** tools provided by `about:debugging`.

Using [Firefox Developer Edition](https://www.mozilla.org/firefox/developer/) (tested with Firefox v66.0), enter **`about:config`** in the URL bar, search for `debugging.new`, select the line for **`devtools.aboutdebugging.new-enabled`**, and set its value to `true` by double-clicking (or right-clicking) on the row.

![image](https://user-images.githubusercontent.com/203725/53616677-9e650880-3b98-11e9-9f42-cc5b3a360d1d.png)
![image](https://user-images.githubusercontent.com/203725/51780101-bd1b3f80-20c0-11e9-9b8c-2852e64c6f4d.png)
![image](https://user-images.githubusercontent.com/203725/51780103-bee50300-20c0-11e9-9b5c-217b9ea59df3.png)
![image](https://user-images.githubusercontent.com/203725/51780104-c2788a00-20c0-11e9-86c7-c218853d0f73.png)
![image](https://user-images.githubusercontent.com/203725/51780107-c6a4a780-20c0-11e9-8ebd-d4bd18205b9f.png)
![image](https://user-images.githubusercontent.com/203725/51780108-c99f9800-20c0-11e9-93f4-c8416fd31c6d.png)


## Crashes
In the unlikely and unfortunate event of a crash, please, if you are willing, do submit the crash report so you can help us improve the stability of Firefox Reality.

You can view on [**crash-stats.mozilla.com**](https://crash-stats.mozilla.com/topcrashers/?product=FirefoxReality) the **top crashers** in the production release versions of Firefox Reality.

In this project’s [list of GitHub Issues](https://github.com/MozillaReality/FirefoxReality/issues), look for [bugs with the `crash 🔥` label](https://github.com/MozillaReality/FirefoxReality/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22crash+%F0%9F%94%A5%22+). To improve the triage and development process, be sure to add the `crash 🔥` label appropriately.

### Triggering a crash
To simulate an application crash in Firefox Reality, you can enter this URL in the address bar:

```
about:crashparent
```

Or from the command-line **Terminal**:

```
adb shell am start -a android.intent.action.VIEW \
    -n org.mozilla.vrbrowser/org.mozilla.vrbrowser.VRBrowserActivity \
    -d "about:crashparent"
```

> **Note:** USB Remote Debugging is required. Ensure your Oculus Go is connected by a micro-USB cable to your PC’s USB port.

**Tip:** To understand Mozilla’s crash reporting system, check out [these developer docs on MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Crash_reporting/Understanding_crash_reports).

## Launching URLs in Firefox Reality from your PC
From your PC’s command-line **Terminal**, enter this command to **launch a URL**, such as https://www.mozilla.org:
 
```
adb shell am start -a android.intent.action.VIEW \
    -n org.mozilla.vrbrowser/org.mozilla.vrbrowser.VRBrowserActivity \
    -d "https://www.mozilla.org"
```

> **Note:** USB Remote Debugging is required. Ensure your Oculus Go is connected by a micro-USB cable to your PC’s USB port.


## Automatically setting VR Projection Mode
If `mozVideoProjection=<mode>_auto` appears in the query-string of a webpage’s URL, Firefox Reality automatically uses the respective Projection Mode for the Fullscreened element (i.e., `document.fullscreenElement`) when Fullscreen mode is entered (i.e., when <element>.requestFullscreen() is called).

Without the `_auto` at the end of the value (e.g., `?mozVideoProjection=360`), the correct Projection Mode is selected, but it requires an additional step by the user of pressing the Projection Mode button (i.e., the VR-goggles icon).

| Name |  `mozVideoProjection` selected after requesting Fullscreen | `mozVideoProjection` selected and projected when requesting Fullscreen |
| --- | --- | --- |
| 2D | _(default)_ | _(default)_ |
| 360 | `360` | `360_auto` |
| 360 Stereo | `360s` | `360s_auto` |
| 180 | `180` | `180_auto` |
| Stereo 180 Left to Right | `180lr` | `180lr_auto` |
| Stereo 180 Top to Bottom | `180tb` | `180tb_auto` |
| 3D Side by Side | `3d` | `3d_auto` |


## Logs
With USB Remote Debugging, from the **Terminal** you can use [`adb logcat`](https://developer.android.com/studio/command-line/logcat) to search for logs generated by Firefox Reality:

```
adb logcat | grep -i "gecko"
```
> **Note:** USB Remote Debugging is required. Ensure your Oculus Go is connected by a micro-USB cable to your PC’s USB port.

This is especially useful for extracting stack traces and URLs for crash reports securely and anonymously submitted (if you grant Firefox Reality permission) to the [`crash-stats.mozilla.com` service](https://crash-stats.mozilla.com/topcrashers/?product=FirefoxReality).
