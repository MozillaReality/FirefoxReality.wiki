You can debug on [any supported headset](https://github.com/mozillareality/firefoxreality#setup-instructions).

## Remote Debugging

1. [Put your VR device into developer mode](Developer-workflow%3A-enabling-developer-mode-on-the-VR-device).

2. Next, enable remote debugging in Firefox Reality's developer options:
    1. Press the **gear icon** in the bottom of the tray to open the browser **Settings**.
    
    ![open Settings from Firefox Reality’s tray](https://user-images.githubusercontent.com/203725/51964321-ffbf7d80-241a-11e9-9290-814d9b296ba8.png)
    
    2. Press **Developer Options**.
    
    ![select Developer Options](https://user-images.githubusercontent.com/203725/51964331-0c43d600-241b-11e9-9230-60486fd7dcce.png)
    
    3. Press the toggles to turn *On* the settings for **`Enable Remote Debugging`** and **`Redirect Remote Debugging`**.
    
    ![Developer Options - default](https://user-images.githubusercontent.com/203725/51964341-0fd75d00-241b-11e9-8944-a381f2489b0c.png)
    
    ![Developer Options - enabled](https://user-images.githubusercontent.com/203725/51964344-12d24d80-241b-11e9-9994-02cbb365f988.png)
    
3. [Install the Android Debug Bridge](https://github.com/MozillaReality/FirefoxReality/wiki/Developer-workflow:-install-ADB).

4. Plug in your VR device with a micro-USB cable to your PC’s USB port and from your PC, open the command-line **Terminal**, and if everything is successfully set up, you will see your headset listed when you run this command:
    
    ```
    adb devices
    ```

5. Install **desktop [Firefox](https://www.mozilla.org/en-US/firefox/new/)** on your PC, and launch it.

### `about:debugging`

Remote Debugging with Firefox desktop’s new _Debugging_ tools.

> **Note:** In future releases of desktop Firefox, the **[WebIDE](https://developer.mozilla.org/en-US/docs/Tools/WebIDE) will be discontinued** and replaced with new **_Debugging_** tools provided by `about:debugging`.

Using [Firefox Developer Edition](https://www.mozilla.org/firefox/developer/) (tested with Firefox v66.0), enter **`about:config`** in the URL bar, search for `debugging.new`, select the line for **`devtools.aboutdebugging.new-enabled`**, and set its value to `true` by double-clicking (or right-clicking) on the row.


| Firefox Reality version  | Supported Firefox versions |
| ------------- | ------------- |
| v1.0 - v1.3   | Firefox 66 - Firefox 69  |
| v1.4  | Firefox 70  |

![image](https://user-images.githubusercontent.com/203725/53616677-9e650880-3b98-11e9-9f42-cc5b3a360d1d.png)
![image](https://user-images.githubusercontent.com/203725/51780101-bd1b3f80-20c0-11e9-9b8c-2852e64c6f4d.png)
![image](https://user-images.githubusercontent.com/203725/51780103-bee50300-20c0-11e9-9b5c-217b9ea59df3.png)
![image](https://user-images.githubusercontent.com/203725/51780104-c2788a00-20c0-11e9-86c7-c218853d0f73.png)
![image](https://user-images.githubusercontent.com/203725/51780107-c6a4a780-20c0-11e9-8ebd-d4bd18205b9f.png)
![image](https://user-images.githubusercontent.com/203725/51780108-c99f9800-20c0-11e9-93f4-c8416fd31c6d.png)

### WebIDE

Remote Debugging with Firefox desktop’s **WebIDE**.

> **Note:** In future releases of desktop Firefox, the **[WebIDE](https://developer.mozilla.org/en-US/docs/Tools/WebIDE) will be discontinued** and replaced with new **_Debugging_** tools provided by `about:debugging`.

1. From desktop Firefox, open the **WebIDE** from the application menu: **Tools > Web Developer > WebIDE**.

2. Press the button for **Install the ADB Helper add-on**.

3. When your VR device is connected to your PC via **USB** and Firefox Reality is opened, you can launch the **WebIDE**. On the right sidebar, under the **USB Devices** section, press the button for your device, e.g. on Oculus Go **Firefox Custom on Android (Pacific)**.
    
    ![screenshot of Firefox’s WebIDE](https://user-images.githubusercontent.com/203725/51966405-44e6ae00-2421-11e9-99a6-4a5cca6b3809.png)

    > **Tip:** If your headset is not detected, try closing and reopening the **WebIDE**: **Tools > Web Developer > WebIDE**.
    
