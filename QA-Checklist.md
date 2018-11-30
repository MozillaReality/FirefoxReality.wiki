# Recommended Hardware
- [Oculus Go (32GB)](https://www.oculus.com/go/)
    - With [Developer Mode](https://youtu.be/tQQDyC2I0R0?t=47) enabled

# Tests

## Crash Reporting
1. Enable by setting `On` in `Settings > Crash Reporting`
2. Launch the URL in Firefox Reality: `about:crashparent`
    ```sh
    adb shell am start -a android.intent.action.VIEW  -n org.mozilla.vrbrowser/org.mozilla.vrbrowser.VRBrowserActivity -d "about:crashparent"
    ```
4. Enter in the Terminal:
    ```sh
    adb logcat filter1:V | grep -i "GeckoCrashReporter: Successfully sent crash report"
    ```
5. If works you should see a line, like so:
    ```sh
    11-28 16:42:37.531  6236  6257 I GeckoCrashReporter: Successfully sent crash report: bp-a0c6a437-e8e7-405e-b91e-1449f0181128
    ```
