## Install the build

First, uninstall any existing build of Firefox Reality, and then [Sideload](https://github.com/MozillaReality/FirefoxReality/wiki/Sideload) the test build.

## Scenarios to test

1. Perform a voice search and click on a result
1. Enter a URL from the keyboard, bookmark, and load from the bookmarks tab
1. Load a streaming 360 video and ensure you can watch it all the way through
1. Load and watch a 2D video and resize the window and ensure it continues playing and you can adjust the size
1. Switching device from right to left handed
1. Switch device to another language and ensure UI and voice search have switched

## Recommended Hardware
- [Oculus Go (32GB)](https://www.oculus.com/go/)
    - With [Developer Mode](https://youtu.be/tQQDyC2I0R0?t=47) enabled

## Crash Reporting
1. Enable by setting `On` in `Settings > Crash Reporting`
1. Launch the URL in Firefox Reality: `about:crashparent`
    ```sh
    adb shell am start -a android.intent.action.VIEW  -n org.mozilla.vrbrowser/org.mozilla.vrbrowser.VRBrowserActivity -d "about:crashparent"
    ```
1. Enter in the Terminal:
    ```sh
    adb logcat filter1:V | grep -i "GeckoCrashReporter: Successfully sent crash report"
    ```
1. If works you should see a line, like so:
    ```sh
    11-28 16:42:37.531  6236  6257 I GeckoCrashReporter: Successfully sent crash report: bp-a0c6a437-e8e7-405e-b91e-1449f0181128
    ```
