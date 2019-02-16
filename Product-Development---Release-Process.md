Coming soon.

<!--
à la
- https://github.com/mozilla-mobile/focus-android/wiki/Sprint-Process
- https://wiki.mozilla.org/Mobile/Firefox_for_iOS/Process
- https://github.com/mozilla-mobile/focus-android/wiki/Feature-&-Issue-workflow
- https://github.com/servo/servo/wiki/Github-challenges
- https://github.com/servo/servo/wiki/Reviewer
- https://github.com/servo/servo/wiki/Governance
- https://github.com/servo/servo/wiki/Code-review
- https://wiki.mozilla.org/Firefox_for_iOS_Train_Schedule
-->

## Producing updated screenshots

When capturing new pictures on the Oculus Go, make sure that the texture and video resolution are increased so that things don't look stretched in the store.

```
adb shell setprop debug.oculus.enableVideoCapture 1
adb shell setprop debug.oculus.videoResolution 1536
adb shell setprop debug.oculus.textureWidth 2560
adb shell setprop debug.oculus.textureHeight 1440
```
```
adb shell setprop debug.oculus.enableVideoCapture 1
adb shell setprop debug.oculus.videoResolution 1536
adb shell setprop debug.oculus.enableVideoCapture 0
mogrify -resize "2560x2560" -gravity center -crop 2560x1440+0+100 *.png
```