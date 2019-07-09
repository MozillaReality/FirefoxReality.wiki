# Supported Platforms/Build table
| Build      | Supported platforms | Supported architectures | Notes |
| :----: | :----: | :----: | :----: |
| oculusvr | Oculus Go, Oculus Quest | arm <br> arm64| |
| oculusvr3dofStore | Oculus Go | arm <br> arm64 | NOT FOR TESTING, STORES ONLY |
| oculusvrStore | Oculus Quest | arm <br> arm64 | NOT FOR TESTING, STORES ONLY |
| svr | Qualcomm <br> ODG | arm <br> arm64 | |
| wavevr | Vice Focus <br> Vive Focus Plus <Pico> | arm <br> arm64 | |
| googlevr | Lenovo Mirage | arm <br> arm64 | |
| noapi | Android emulator | x86 <br> arm64 | Emulator |

# Official Releases
[Latest release](https://github.com/MozillaReality/FirefoxReality/releases/latest)

[Release history](https://github.com/MozillaReality/FirefoxReality/releases)

# Staging
- Go to https://github.com/MozillaReality/FirefoxReality/commits/master
- Click on the green check mark (a red `x` means it failed)
- If there is only a staging build clicking the green check mark will open the taskcluster build for that commit to master.
- If it is also a release build, the green check will have a drop down with a link for the release build and a link for the staging build of that commit.

# Build name anatomy
| App name | Version | Version code | Platform | Architecture | Build type | File name |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| FirefoxReality | 1.2.3 | 31652030 | googlevr | arm | release-signed-aligned | FirefoxReality-1.2.3-31652030-googlevr-arm-release-signed-aligned.apk |
| FirefoxReality | 1.2.3 | 31652030 | googlevr | arm | staging-signed-aligned | FirefoxReality-1.2.3-31652030-googlevr-arm-staging-signed-aligned.apk |
| FirefoxReality | 1.2.3 | 31652030 | googlevr | arm | debug | FirefoxReality-1.2.3-31652030-googlevr-arm-debug.apk |