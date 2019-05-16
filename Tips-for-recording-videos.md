## Oculus Go

1. Sharing > Record Video
2. Press Oculus button on controller
3. Do stuff in FxR
4. Press Oculus button on controller
5. Sharing > Stop Video
6. Load Android File Transfer on Mac: `sdcard` > `oculus` > `VideoShots`

    Or run this:

    ```
    adb shell ls -al /sdcard/oculus/VideoShots
    adb pull /sdcard/oculus/VideoShots
    ```

## Vive Focus
```
export VIDEO_FN=fxr_$(date +%F_%T) && adb shell screenrecord /sdcard/$VIDEO_FN && adb pull /sdcard/$VIDEO_FN
```

<hr>

Each value can be set independently meaning you can change resolution without changing FPS and vice versa we default to(1024x1024 @ 60fps w/ 5000000 bitrate (5Mbps) in the absence of setprops 
```
adb shell setprop debug.oculus.capture.width 1920 
adb shell setprop debug.oculus.capture.height 1080 
adb shell setprop debug.oculus.capture.fps 30 
adb shell setprop debug.oculus.capture.bitrate 10000000 
```

You probably want to change the FOV to match the 1080p resolution as well: 
```
adb shell setprop debug.oculus.eyeFovDown 39 
adb shell setprop debug.oculus.eyeFovUp 38 
adb shell setprop debug.oculus.eyeFovOutward 50 
adb shell setprop debug.oculus.eyeFovInward 50 
```

You can (optionally) change the games back buffer to render 1 to 1 with capture size 
```
adb shell setprop debug.oculus.textureWidth 1920 
adb shell setprop debug.oculus.textureHeight 1080 
```

Turn off foviation, dynamic clocking and bump cpu / gpu levels to max 
```
adb shell setprop debug.oculus.foveation.level 0 
adb shell setprop debug.oculus.adaclocks.force 0 
adb shell setprop debug.oculus.cpuLevel -1 
adb shell setprop debug.oculus.gpuLevel -1 
```

Instructions: boot up HMD, enter those adb commands, tap the power button to power cycle the screen (just the screen, not the device). Launch your app and record. Reboot to reset these values to what they used to be.

The following setting will cause the Go to record a new clip for each new application launched. 
```
adb shell setprop debug.oculus.enableVideoCapture 1
```
