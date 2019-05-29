# Localization

Localization (often abbreviated to "L10n" in computing contexts) of Firefox Reality refers to the ongoing process of adapting Firefox Reality for a specific region or language by translating text and adding locale-specific components.

Firefox Reality L10n builds on the internationalization ("i18n") provided by the Android operating system. The most visible user-facing component of this is the language and script used in the user interface. All user-facing strings of text used in Firefox Reality are gathered into a strings XML file and the contents of this file are translated between supported languages using Mozilla's community-driven volunteer translation system.

Do you think support for your preferred language and script can be improved? We invite you to contribute. Contributions are managed through Mozilla's [_Pontoon_ system](https://pontoon.mozilla.org/).

Here (in alphabetical order) are direct links to the translations for Firefox Reality for each of the supported languages:
* (Chinese (China))[https://pontoon.mozilla.org/zh-CN/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]
* (Chinese (Taiwan))[https://pontoon.mozilla.org/zh-TW/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]
* (French)[https://pontoon.mozilla.org/fr/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]
* (German)[https://pontoon.mozilla.org/de/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]
* (Italian)[https://pontoon.mozilla.org/it/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]
* (Japanese)[https://pontoon.mozilla.org/ja/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]
* (Korean)[https://pontoon.mozilla.org/ko/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]
* (Russian)[https://pontoon.mozilla.org/ru/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]
* (Spanish)[https://pontoon.mozilla.org/es/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]
* (Spanish (Spain))[https://pontoon.mozilla.org/es-ES/android-l10n/MozillaReality/FirefoxReality/app/src/main/res/values/strings.xml/]

# Index of localized strings

<!-- From the strings.xml file -->
# strings.xml
## keyboard_enter_label
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used on the virtual keyboard to label the <strong>Enter</strong> key.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>Keyboard should open, and you should see the <strong>Enter</strong> key (stylized in uppercase letters as <strong>ENTER</strong>).</dd>
</dl>

## permission_allow
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the button that means the user accepts the permission requested for in the permission dialog box.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: <a href="https://permission.site/">https://permission.site/</a></dd>
        <dd>3. Press the <b>Camera</b> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. There should be a button with the text, <strong>Allow</strong>.</dd>
</dl>

## permission_reject
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the button that means the user rejects the permission requested for in the permission dialog box.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: <a href="https://permission.site/">https://permission.site/</a></dd>
        <dd>3. Press the <strong>Camera</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. There should be a button with the text, <strong>Don’t Allow</strong>.</dd>
</dl>

## permission_camera
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string will be displayed in a dialog box presented to the user
        when the application needs to request permission to access the device's camera.
        <em>%1$s</em> will be replaced at runtime with the website's domain name.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: <a href="https://permission.site/">https://permission.site/</a></dd>
        <dd>3. Press the <strong>Camera</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A permissions dialog should open asking the question, <strong>Will you allow permission.site to use your camera?</strong>, and two buttons, <strong>Allow</strong> and <strong>Don’t Allow</strong>.</dd>
</dl>

## permission_microphone
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string will be displayed in a dialog box presented to the user
        when the application needs to request permission to access the device's microphone.
        <em>%1$s</em> will be replaced at runtime with the website's domain name.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: <a href="https://permission.site/">https://permission.site/</a></dd>
        <dd>3. Press the <strong>Microphone</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A permissions dialog should open asking the question, <strong>Will you allow permission.site to use your microphone?</strong>, and two buttons, <strong>Allow</strong> and <strong>Don’t Allow</strong>.</dd>
</dl>

## permission_camera_and_microphone
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string will be displayed in a dialog box presented to the user
        when the application needs to request permission to access the device's camera and microphone.
        <em>%1$s</em> will be replaced at runtime with the website's domain name.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: <a href="https://permission.site/">https://permission.site/</a></dd>
        <dd>3. Press the <strong>Camera + Microphone</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A permissions dialog should open asking the question, <strong>Will you allow permission.site to use your camera and microphone?</strong>, and two buttons, <strong>Allow</strong> and <strong>Don’t Allow</strong>.</dd>
</dl>

## permission_location
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string will be displayed in a dialog box presented to the user
        when the application needs to request permission to access the device's geographic location.
        <em>%1$s</em> will be replaced at runtime with the website's domain name.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: <a href="https://permission.site/">https://permission.site/</a></dd>
        <dd>3. Press the <strong>Location</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A permissions dialog should open asking the question, <strong>Will you allow permission.site to use your location?</strong>, and two buttons, <strong>Allow Location Access</strong> and <strong>Don’t Allow</strong>.</dd>
</dl>

## permission_notification
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string will be displayed in a dialog box presented to the user
        when the application needs to request permission to send browser-level
        push notifications from a particular website (i.e., same origin).
        <em>%1$s</em> will be replaced at runtime with the website's domain name.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: <a href="https://permission.site/">https://permission.site/</a></dd>
        <dd>3. Press the <strong>Notifications</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A permissions dialog should open asking the question, <strong>Will you allow permission.site to send notifications?</strong>, and two visible buttons, <strong>Allow Notifications</strong> and <strong>Not Now</strong>, with a third button that appears upon pressing the down-arrow icon in the <strong>Not Now</strong> button: <strong>Never Allow</strong>.</dd>
</dl>

## permission_read_external_storage
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string will be displayed in a dialog box presented to the user when the application needs to request permission to access the device's external storage such as the sdcard. <em>%1$s</em> will be replaced at runtime with the website's domain name.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: <a href="file:///sdcard/">file:///sdcard/</a></dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A permissions dialog should open asking the question,
           <strong>Will you allow permission.site to read your external storage?</strong>, and two buttons,
           <strong>Allow</strong> and <strong>Don’t Allow</strong>.</dd>
</dl>

## permission_persistent_storage
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string will be displayed in a dialog box presented to the user when the application needs to request permission to access the device's external storage such as the sdcard. <em>%1$s</em> will be replaced at runtime with the website's domain name.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: <a href="file:///sdcard/">file:///sdcard/</a></dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A permissions dialog should open asking the question,
           <strong>Will you allow permission.site to store data in persistent storage?</strong>, and two buttons,
           <strong>Allow</strong> and <strong>Don’t Allow</strong>.</dd>
</dl>

## settings_version
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the Settings dialog box and how the user can know which version of the application they are currently running. <em>%1$s</em> will be replaced at runtime with the application version number.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Under the app logo, the following string should show: <strong>version 1.1</strong></dd>
</dl>

## settings_crash_reporting
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the Settings dialog box and is used to label an On/Off switch which toggles whether an application crash is reported without first prompting the user.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. An option should appear with the text, <strong>Crash Reporting</strong>.</dd>
</dl>

## settings_telemetry
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the Settings dialog box and is used to label an On/Off switch which toggles whether browser-level Telemetry is reported back to Mozilla.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. An option should appear with the text, <strong>Telemetry</Strong>.</dd>
</dl>

## settings_privacy
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a button that, when pressed, loads a website that describes Mozilla's Privacy Policy.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. An option should appear with the text, <strong>Privacy Policy</strong>.</dd>
</dl>

## settings_developer_options
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a button in the settings dialog that when pressed
         opens a dialog box that contains setting an application or Web developer might want to change.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. An option should appear with the text, <strong>Developer Options</strong>.</dd>
</dl>

## settings_language
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a button in the <strong>Settings</strong> dialog window that, when pressed, opens a dialog box that contains language-related settings.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. An option should appear with the text, <strong>Language</strong>.</dd>
</dl>

## settings_language_choose_language_webpage_content
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a button in the <strong>Settings</strong> dialog window that, when pressed, opens a dialog box that contains language-related settings.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## settings_language_choose_language_voice_search
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a button in the <strong>Settings</strong> dialog window that, when pressed, opens a dialog box that contains language-related settings.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Click on <strong>Language</strong> .</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A new dialog should show.</dd>
        <dd>2. There should be a text saying <strong>Choose your preferred language for voice search</strong>.</dd>
</dl>

## settings_language_english
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a radio button in the <strong>Settings</strong> Language dialog that, when pressed,
        changes the app and the language of the speech-recognition-based search to <strong>English (US)</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Several radio buttons should show, one of which is <strong>English (US)</strong>.</dd>
</dl>

## settings_language_traditional_chinese
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a radio button in the <strong>Settings</strong> Language dialog that, when pressed,
        changes the app and the language of the speech-recognition-based search to <strong>Chinese (Traditional/Zhuyin)</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Several radio buttons should show, one of which is <strong>Chinese (Traditional/Zhuyin)</strong>.</dd>
</dl>

## settings_language_simplified_chinese
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a radio button in the <strong>Settings</strong> Language dialog that, when pressed,
        changes the app and the language of the speech-recognition-based search to <strong>Chinese (Simplified/Pinyin)</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Several radio buttons should show, one of which is <strong>Chinese (Simplified/Pinyin)</strong>.</dd>
</dl>

## settings_language_japanese
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a radio button in the <strong>Settings</strong> Language dialog that, when pressed,
        changes the app and the language of the speech-recognition-based search to <strong>Japanese</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Several radio buttons should show, one of which is <strong>Japanese</strong>.</dd>
</dl>

## settings_language_french
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a radio button in the <strong>Settings</strong> Language dialog that, when pressed,
        changes the app and the language of the speech-recognition-based search to <strong>French</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Several radio buttons should show, one of which is <strong>French</strong>.</dd>
</dl>

## settings_language_german
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a radio button in the <strong>Settings</strong> Language dialog that, when pressed,
        changes the app and the language of the speech-recognition-based search to <strong>German</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Several radio buttons should show, one of which is <strong>German</strong>.</dd>
</dl>

## settings_language_spanish
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a radio button in the <strong>Settings</strong> Language dialog that, when pressed,
        changes the app and the language of the speech-recognition-based search to <strong>Spanish</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Several radio buttons should show, one of which is <strong>Spanish</strong>.</dd>
</dl>

## settings_language_korean
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a radio button in the <strong>Settings</strong> Language dialog that, when pressed,
        changes the app and the language of the speech-recognition-based search to <strong>Korean</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Several radio buttons should show, one of which is <strong>Korean</strong>.</dd>
</dl>

## settings_language_italian
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a radio button in the <strong>Settings</strong> Language dialog that, when pressed,
        changes the app and the language of the speech-recognition-based search to <strong>Italian</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Several radio buttons should show, one of which is <strong>Italian</strong>.</dd>
</dl>

## settings_display
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a button in the <strong>Settings</strong> dialog window that, when pressed, opens a dialog box that contains display-related settings: window size, pixel density, etc.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. An option should appear with the text, <strong>Display</strong>.</dd>
</dl>

## settings_controller_options
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a button in the <strong>Settings</strong> dialog window that, when pressed, opens a dialog box that contains controller-related options: pointer color and scroll direction.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. An option should appear with the text, <strong>Controller Options</strong>.</dd>
</dl>

## settings_report_speech_data
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the <strong>Settings</strong> dialog window and, is used to label an, On/Off switch that enables/disables the speech-data reporting.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. An option should appear with the text, <strong>Report Speech Data</strong>.</dd>
</dl>

## settings_report_issue
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a button that, when pressed, loads a website that allows the user file an issue or problem they may have encountered while using the application or while visiting a site.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. An option should appear with the text, <strong>Report an Issue</strong>.</dd>
</dl>

## settings_version_developer
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used in place of the <strong>settings_version</strong> string (e.g., <strong>version 1.1</strong>) when the user is running a developer-build version of the app.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. Under the version number there should be text saying, <strong>Developer Build</strong>.</dd>
</dl>

## restart_dialog_restart
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is the title of a dialog box shown to the user when a settings change requires the application to restart.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
        <dd>3. Enable the <strong>Environment Override</strong> setting.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with the text, <strong>Restart Required</strong>.</dd>
</dl>

## restart_dialog_text
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is the text displayed in the restart dialog box explaining why the restart is required. <em>%1$s</em> will be replaced at runtime with the app's name.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
        <dd>3. Enable the <strong>Environment Override</strong> setting.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with the text, <strong>You must restart Firefox Reality in order to complete changes. Would you like to do that now</strong>.</dd>
</dl>

## restart_now_dialog_button
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label the button the user presses to restart the application in the restart dialog.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
        <dd>3. Enable the <strong>Environment Override</strong> setting.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with the text, <strong>Restart Now</strong>.</dd>
</dl>

## restart_later_dialog_button
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label the button the user presses to postpone the app restart.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
        <dd>3. Enable the <strong>Environment Override</strong> setting.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with the text, <strong>Restart Later</strong>.</dd>
</dl>

## developer_options_remote_debugging
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels an On/Off switch in the <strong>Developer Options</strong> dialog
        and is used to toggle remote debugging of website content in the application.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with a field labeled with the text, <strong>Enable Remote Debugging</strong>.</dd>
</dl>

## developer_options_show_console
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels an On/Off switch in the <strong>Developer Options</strong> dialog
        and is used to toggle redirecting JavaScript Console output to the Android Logcat (i.e., `adb logcat`).</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with a field labeled with the text, <strong>Redirect Console to Logcat</strong>.</dd>
</dl>

## developer_options_env_override
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels an On/Off switch in the developer options dialog
        and is used to.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with a field labeled with the text, <strong>Enable Environment Override</strong>.</dd>
</dl>

## developer_options_multiprocess
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels an On/Off switch in the developer options dialog and is used to toggle running content in a separate process.
        Multiprocessing: the running of two or more programs or sequences of instructions simultaneously by a computer with more than one central processor.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with a field labeled with the text, <strong>Enable Multiprocess</strong>.</dd>
</dl>

## developer_options_servo
<dl>
    <dt><strong>Description</strong></dt>
        <dd>The string labels an On/Off switch in the developer options dialog and is used to toggle enabling servo.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with a field labeled with the text, <strong>Enable Servo</strong>.</dd>
</dl>

## developer_options_display_density
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a numerical-entry field where the user may set a new value to use for the display density.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with fields labeled with the text, <strong>Display Density</strong>.</dd>
</dl>

## developer_options_window_size
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label two integer-entry fields where the default width and height of the browser window may be set.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear with fields labeled with the text, <strong>Window Size:</strong>.</dd>
</dl>

## developer_options_edit
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label buttons to enable editing of text fields in the <strong>Developer Options</strong> dialog. Pressing this button switches the text to editable-text fields so their values may be changed.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear. - all the editable options edit buttons should have the text <strong>Edit</strong>.</dd>
</dl>

## developer_options_save
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label the <strong>Edit</strong> button once it has been pressed by the user. It indicates that, when the button is pressed, the user's edits will be saved.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
        <dd>2. Press any edit button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. The edit button text should change to <strong>Save</strong>.</dd>
</dl>

## developer_options_display_dpi
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a numerical entry field where the user may enter a new value for the virtual displays Dots Per Inch (DPI).</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
        <dd>3. Press any edit button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. An option description should be <strong>Display DPI:</strong>.</dd>
</dl>

## developer_options_max_window_size
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label two integer entry fields that will allow the user to adjust the maximum window size in the X and Y dimensions.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. An option description should be <strong>Max. Window Size:</strong>.</dd>
</dl>

## developer_options_msaa
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label radio buttons for setting Multi-Sample Anti-Aliasing (MSAA) in VR Immersive Mode.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. An option description should be <strong>MSAA</strong>.</dd>
</dl>

## developer_options_msaa_disabled
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label the MSAA radio button that disables MSAA in Immersive Mode.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The first radio button option in the MSAA setting should be <strong>Disabled</strong>.</dd>
</dl>

## developer_options_msaa_2
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label the MSAA radio button that enables two times MSAA in Immersive Mode.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The second radio button option in the MSAA setting should be <strong>2x</strong>.</dd>
</dl>

## developer_options_msaa_4
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label the MSAA radio button that enables two times MSAA in Immersive Mode.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The third radio button option in the MSAA setting should be <strong>4x</strong>.</dd>
</dl>

## developer_options_ua_mode
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label a set of radio buttons that allow the user to change the user-agent (UA) string of the browser.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. An option description should be <strong>User-Agent Mode</strong>.</dd>
</dl>

## developer_options_ua_desktop
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label the desktop user-agent radio button of the <strong>User-Agent Mode</strong> settings option.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The second radio button option in the <strong>User-Agent Mode</strong> setting should be <strong>Desktop</strong>.</dd>
</dl>

## developer_options_ua_mobile
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label the desktop user-agent radio button of the <strong>User-Agent Mode</strong> settings option.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The first radio button option in the <strong>User-Agent Mode</strong> setting should be <strong>Mobile</strong>.</dd>
</dl>

## developer_options_ua_vr
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used to label the desktop user-agent radio button of the <strong>User-Agent Mode</strong> settings option.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The third radio button option in the <strong>User-Agent Mode</strong> setting should be <strong>VR</strong>.</dd>
</dl>

## developer_options_reset
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string describes what the <strong>Reset</strong> button in the developer options does which is restore all the developer settings to their default value.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The last option description should be <strong>Reset Developer Settings</strong>.</dd>
</dl>

## developer_options_reset_button
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the <strong>Reset</strong> button that restores the default developer settings values.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The last option button text should be <strong>Reset</strong>.</dd>
</dl>

## developer_options_environments
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string describes the radio buttons used to select the user's background environment (seen while not in Immersive Mode).</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. An option description should be <strong>Environment</strong>.</dd>
</dl>

## developer_options_env_void
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the radio button that selects the <strong>Void</strong> environment.
        The <strong>Void</strong> environment is an empty space that surrounds the user in empty, black space.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The first radio button option in the <strong>Environment</strong> setting should be <strong>Void</strong>.</dd>
</dl>

## developer_options_env_cave
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the radio button that selects the <strong>Cave</strong> environment.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The second radio button option in the <strong>Environment</strong> setting should be <strong>Cave</strong>.</dd>
</dl>

## developer_options_env_meadow
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the radio button that selects the <strong>Meadow</strong> environment.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The third radio button option in the <strong>Environment</strong> setting should be <strong>Meadow</strong>.</dd>
</dl>

## developer_options_pointer_color
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string describes the radio buttons used to select the pointer color.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. An option description should be <strong>Pointer Color</strong>.</dd>
</dl>

## developer_options_pointer_purple
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the radio button that sets the pointer color to purple.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The second radio button option in the <strong>Pointer Color</strong> setting should be <strong>Purple</strong>.</dd>
</dl>

## developer_options_pointer_white
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the radio button that sets the pointer color to white.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. The second radio button option in the <strong>Pointer Color</strong> setting should be <strong>White</strong>.</dd>
</dl>

## on
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed below the On/Off switch to indicate a switch's current state as 'On'.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. A dialog should appear.
        - For any enabled switch option the color should be green and the text should be <strong>On</strong>.</dd>
</dl>

## off
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed below the On/Off switch to indicate a switch's current state as 'Off'.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>2. Press the <strong>Developer Options</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A dialog should appear.</dd>
        <dd>2. A dialog should appear.
        - For any enabled switch option the color should be green and the text should be <strong>Off</strong>.</dd>
</dl>

## voice_search_start
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the voice-search dialog box that is shown to the user when they press the button used to initiate Voice Search.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the microphone icon in the URL bar.</dd>
        <dd>2. If prompted with a dialog box, accept the permission.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A Voice Search dialog should show.</dd>
        <dd>2. This main text should appear: <strong>What would you like to search on the Web?</strong>.</dd>
</dl>

## voice_search_example
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the voice-search dialog box that is shown to the user when they press the button used to initiate Voice Search.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the microphone icon in the URL bar.</dd>
        <dd>2. If prompted with a dialog box, accept the permission.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A Voice Search dialog should show.</dd>
        <dd>2. This secondary text should appear: <strong>Example: Please say, ”360 videos, weather, news…”</strong></dd>
</dl>

## voice_search_decoding
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a dialog box show to the user while the Voice Search is being performed. It indicates that the search query is running and they should wait for the result.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the microphone icon in the URL bar.</dd>
        <dd>2. If prompted with a dialog box, accept the permission.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A Voice Search dialog should show.</dd>
        <dd>2. Search anything using the voice input.</dd>
        <dd>3. The main text in the dialog should be <strong>Searching…</strong> while the search query is being processed.</dd>
</dl>

## voice_search_error
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a dialog box show to the user while the Voice Search is being performed. It indicates that the search query is running and they should wait for the result.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the microphone icon in the URL bar.</dd>
        <dd>2. If prompted with a dialog box, accept the permission.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A Voice Search dialog should show.</dd>
        <dd>2. Make the Voice Search fail (any sound that is not a word will work).</dd>
        <dd>3. The main text in the dialog should read, <strong>Sorry! I could not understand.</strong>.</dd>
</dl>

## voice_search_try_again
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a dialog box after a failed Voice Search and the system is prompting the user to try the Voice Search again.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the microphone icon in the URL bar.</dd>
        <dd>2. If prompted with a dialog box, accept the permission.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A Voice Search dialog should show.</dd>
        <dd>2. Make the Voice Search fail (any sound that is not a word will work).</dd>
        <dd>3. The secondary text in the dialog should read, <strong>Please try again.</strong>.</dd>
</dl>

## voice_search_permission_after_decline
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a dialog after the user has declined permission to use the device's microphone. It explains why Voice Search is not working.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the microphone icon in the URL bar.</dd>
        <dd>2. If prompted with a dialog box, reject the permission.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A Voice Search dialog should show.</dd>
        <dd>2. The main text in the dialog should read, <strong>Please allow microphone access to use the Voice Search.</strong></dd>
</dl>

## search_placeholder
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the URL bar when it is empty. It informs the user that they may use the URL bar to search the Web or enter a Web address.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Open the app.</dd>
        <dd>2. Look down, and look at the URL bar.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. The placeholder text of the URL bar (i.e., when the URL bar does not contain any user-inputted text) hould be <strong>Search the Web or enter address</strong>.</dd>
</dl>

## cancel_button
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels a button that is used to cancel an action.
        This appears in such contexts as dialog boxes, <strong>select</strong> menus, etc.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: https://mzl.la/2F7nSQ6</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A page should load, and there should be various form test cases.</dd>
        <dd>2. Appearing next to the <strong>Select box allowing multiple selections:</strong> label, there is a menu that contains a list of fruits (i.e., the <strong>select multiple</strong> field).</dd>
        <dd>3. Press anywhere inside the that menu.</dd>
        <dd>4. A dialog should appear.</dd>
        <dd>5. There should a button at the bottom of the dialog with the text, <strong>Cancel</strong>.</dd>
</dl>

## ok_button
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels a button that is used to approve an action.
        This appears in such contexts as dialog boxes, <strong>select</strong> menus, etc.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>1. Press the URL bar.</dd>
        <dd>2. Enter this URL: https://mzl.la/2F7nSQ6</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>1. A page should load, and there should be various form test cases.</dd>
        <dd>2. Appearing next to the <strong>Select box allowing multiple selections:</strong> label, there is a menu that contains a list of fruits (i.e., the <strong>select multiple</strong> field).</dd>
        <dd>3. Press anywhere inside the that menu.</dd>
        <dd>4. A dialog should appear.</dd>
        <dd>5. There should a button at the bottom of the dialog with the text, <strong>OK</strong>.</dd>
</dl>

## back_button
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels a button that is used to approve an action.
        This appears in such contexts as dialog boxes, <strong>select</strong> menus, etc.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## crash_dialog_heading
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a dialog after an application crash.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the <strong>Settings</strong> button in the browser's tray of menu options.</li>
        <li>Press the <strong>Developer Options</strong> button.</li>
        <li>Enable the <strong>Multiprocess</strong> option (i.e., the <strong>On</strong> text is visible).</li>
        <li>Exit the <strong>Developer Options</strong> and the <strong>Settings</strong> dialog.</li>
        <li>Enter this URL: about:crashcontent</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>A dialog should appear.</li>
        <li>2. The dialog title should be <strong>We had an issue and crashed</strong>.</li>
    </ol>
</dl>

## crash_dialog_message
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string explains why Mozilla would like the user to allow the crash data to be uploaded. <em>%1$s</em> will be replaced at runtime with the app's domain name.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the <strong>Settings</strong> button in the browser's tray of menu options.</li>
        <li>Press the <strong>Developer Options</strong> button.</li>
        <li>Enable the <strong>Multiprocess</strong> option (i.e., the <strong>On</strong> text is visible).</li>
        <li>Exit the <strong>Developer Options</strong> and the <strong>Settings</strong> dialog.</li>
        <li>Enter this URL: about:crashcontent</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>A dialog should appear.</li>
        <li>2. The dialog title should be <strong>We had an issue and crashed</strong>.</li>
    </ol>
</dl>

## crash_dialog_send_data
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels a checkbox in the crash dialog box. When checked, the user will no longer be prompted for permission to upload crash data after an application crash.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the <strong>Settings</strong> button in the browser's tray of menu options.</li>
        <li>Press the <strong>Developer Options</strong> button.</li>
        <li>Enable the <strong>Multiprocess</strong> option (i.e., the <strong>On</strong> text is visible).</li>
        <li>Exit the <strong>Developer Options</strong> and the <strong>Settings</strong> dialog.</li>
        <li>Enter this URL: about:crashcontent</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>A dialog should appear.</li>
        <li>A checkbox should appear, labeled next to it with this text: <strong>Always send data without asking</strong>.</li>
    </ol>
</dl>

## learn_more_button
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels a button that, when pressed, allows the user to learn more about the currently open dialog.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the <strong>Settings</strong> button in the browser's tray of menu options.</li>
        <li>Press the <strong>Developer Options</strong> button.</li>
        <li>Enable the <strong>Multiprocess</strong> option (i.e., the <strong>On</strong> text is visible).</li>
        <li>Exit the <strong>Developer Options</strong> and the <strong>Settings</strong> dialog.</li>
        <li>Enter this URL: about:crashcontent</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>A dialog should appear.</li>
        <li>The should be a button at the bottom of the dialog with the text <strong>Learn More</strong>.</li>
    </ol>
</dl>

## do_not_sent_button
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels a button that, when pressed, prevents browser-level crash data from being sent to Mozilla.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the <strong>Settings</strong> button in the browser's tray of menu options.</li>
        <li>Press the <strong>Developer Options</strong> button.</li>
        <li>Enable the <strong>Multiprocess</strong> option (i.e., the <strong>On</strong> text is visible).</li>
        <li>Exit the <strong>Developer Options</strong> and the <strong>Settings</strong> dialog.</li>
        <li>Enter this URL: about:crashcontent</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>A dialog should appear.</li>
        <li>The should be a button at the bottom of the dialog with the text <strong>Do Not Send</strong>.</li>
    </ol>
</dl>

## send_data_button
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels a button that, when pressed, allows the crash data to be sent to Mozilla.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Press the <strong>Settings</strong> button in the browser's tray of menu options.</li>
        <li>Press the <strong>Developer Options</strong> button.</li>
        <li>Enable the <strong>Multiprocess</strong> option (i.e., the <strong>On</strong> text is visible).</li>
        <li>Exit the <strong>Developer Options</strong> and the <strong>Settings</strong> dialog.</li>
        <li>Enter this URL: about:crashcontent</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>A dialog should appear.</li>
        <li>The should be a button at the bottom of the dialog with the text <strong>Send Data</strong>.</li>
    </ol>
</dl>

## brightness_mode_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string appears in the tooltip for the button to change the <strong>Brightness</strong> (i.e., the brightness level of the background environment), in particular when playing a video.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## brightness_mode_normal
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the radio option that selects the <strong>Normal</strong> background in the <strong>Brightness</strong> mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## brightness_mode_dark
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the radio option that selects the <strong>Dark</strong> background in the <strong>Brightness</strong> mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## brightness_mode_void
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the radio option that selects the <strong>Void</strong> background in the <strong>Brightness</strong> mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## video_mode_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels a button to open the Video Projection selector.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## video_mode_3d_side
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed when selecting a video playback mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Enter this URL: https://youtube.com</li>
        <li>Choose any video to play.</li>
        <li>Make the video play in fullscreen mode.</li>
        <li>A video-playback controls bar should appear under the browser window.</li>
        <li>Press the video projection icon (glasses).</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>First item in the list should be <strong>3D Side by Side</strong>.</li>
    </ol>
</dl>

## video_mode_360
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed when selecting a video playback mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Enter this URL: https://youtube.com</li>
        <li>Choose any video to play.</li>
        <li>Make the video play in fullscreen mode.</li>
        <li>A video-playback controls bar should appear under the browser window.</li>
        <li>Press the video projection icon (glasses).</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>Second item in the list should be <strong>360</strong>.</li>
    </ol>
</dl>

## video_mode_360_stereo
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed when selecting a video playback mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Enter this URL: https://youtube.com</li>
        <li>Choose any video to play.</li>
        <li>Make the video play in fullscreen mode.</li>
        <li>A video-playback controls bar should appear under the browser window.</li>
        <li>Press the video projection icon (glasses).</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>Third item in the list should be <strong>360 Stereo</strong>.</li>
    </ol>
</dl>

## video_mode_180
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed when selecting a video playback mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Enter this URL: https://youtube.com</li>
        <li>Choose any video to play.</li>
        <li>Make the video play in fullscreen mode.</li>
        <li>A video-playback controls bar should appear under the browser window.</li>
        <li>Press the video projection icon (glasses).</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>Fourth item in the list should be <strong>180</strong>.</li>
    </ol>
</dl>

## video_mode_180_left_right
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed when selecting a video playback mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Enter this URL: https://youtube.com</li>
        <li>Choose any video to play.</li>
        <li>Make the video play in fullscreen mode.</li>
        <li>A video-playback controls bar should appear under the browser window.</li>
        <li>Press the video projection icon (glasses).</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>Fifth item in the list should be <strong>Stereo 180 Left to Right</strong>.</li>
    </ol>
</dl>

## video_mode_180_top_bottom
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed when selecting a video playback mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Enter this URL: https://youtube.com</li>
        <li>Choose any video to play.</li>
        <li>Make the video play in fullscreen mode.</li>
        <li>A video-playback controls bar should appear under the browser window.</li>
        <li>Press the video projection icon (glasses).</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>Sixth item in the list should be <strong>Stereo 180 Top to Bottom</strong></li>
    </ol>
</dl>

## video_mode_2d
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed when selecting a video playback mode.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Enter this URL: https://youtube.com</li>
        <li>Choose any video to play.</li>
        <li>Make the video play in fullscreen mode.</li>
        <li>A video-playback controls bar should appear under the browser window.</li>
        <li>Press the video projection icon (glasses).</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>Seventh item in the list should be <strong>2D</strong></li>
    </ol>
</dl>

## video_controls_play
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip in the video controls UI.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## video_controls_pause
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip in the video controls UI.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## video_controls_mute
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip in the video controls UI.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## video_controls_unmute
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip in the video controls UI.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## video_controls_volume
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip in the video controls UI.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## video_controls_seek_forward
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip in the video controls UI (e.g., <strong>Seek +30 seconds</strong>).</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## video_controls_seek_backward
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip in the video controls UI (e.g., <strong>Seek -15 seconds</strong>).</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## video_controls_live
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the video control seekbar when the media is not seekable (e.g., a live video stream). Prefer a short text because it affects the width of the seek bar.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## bookmarks_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed as the title of the Bookmarks List, which contains the user's bookmarked websites.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## bookmarks_remove
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip that appears when a user hovers
        over an icon representing <strong>Remove Bookmark</strong> for an individual bookmark
        item listed in the Bookmarks List.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## bookmarks_edit
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip that appears when a user hovers over an icon representing <strong>Edit This Bookmark</strong> for an individual bookmarkitem listed in the Bookmarks List.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## bookmarks_search
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed as placeholder text in the search field in the Bookmarks List.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## bookmarks_bookmark
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip in the bookmark button in the URL bar.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## bookmarks_recent
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the Bookmarks List for as the header of the most recently bookmarked items.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## bookmarks_show_all
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the Bookmarks List as a tooltip of the button for showing all the bookmarks.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## display_options_reset
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the <strong>Reset</strong> button that restores the default display settings values.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>Press the <strong>Display</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>A dialog should appear.</dd>
        <dd>The last option button text should be <strong>Reset</strong>.</dd>
</dl>

## language_options_reset
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string labels the <strong>Reset</strong> button that restores the default voice search language settings values.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>Press the <strong>Settings</strong> button in the browser's tray of menu options.</dd>
        <dd>Press the <strong>Language</strong> button.</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>A dialog should appear.</dd>
        <dd>The last option button text should be <strong>Reset</strong>.</dd>
</dl>

## col_name
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the table column name (in the browser's <strong>Bookmarks</strong> list) for the <strong>Name</strong> of the bookmarked website.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## col_tags
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the table column name (in the browser's <strong>Bookmarks</strong> list) for the <strong>Tags</strong> of the bookmarked website.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## col_url
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the table column name (in the browser's <strong>Bookmarks</strong> list) for the <strong>Location</strong> (or <strong>URL</strong> or <strong>Address</strong>) of the bookmarked website.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## col_most_recent_visit
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the table column name (in the browser's <strong>Bookmarks</strong> list) for the date of when the bookmarked website was most recently visited.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## col_date_added
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the table column name (in the browser's <strong>Bookmarks</strong> list) for the date of when the website was bookmarked.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## col_date_last_modified
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the table column name (in the browser's <strong>Bookmarks</strong> list) for the date of when the bookmarked website was last edited.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## back_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that appears upon hovering the <strong>Back</strong> button in the browser's navigation bar. <strong>Back</strong> refers to going back one page in <strong>History</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## forward_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that appears upon hovering the <strong>Forward</strong> button in the browser's navigation bar. <strong>Forward</strong> refers to going back one page in <strong>History</strong>.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## refresh_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that appears upon hovering the <strong>Refresh</strong> button in the browser's navigation bar. <strong>Refresh</strong> refers to reloading the current page.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## home_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that appears upon hovering the 'Home' button in the browser's navigation bar. <strong>Home</strong> refers to the browser's start page (e.g., the Firefox Reality Home Page).</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## voice_search_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that appears upon hovering the <strong>Voice Search</strong> (microphone) button in the browser's navigation bar. <strong>Voice Search</strong> refers to the browser's system for searching the Web using speech-to-text recognition.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## site_info_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that when clicking the <strong>Info</strong> (ⓘ) icon visible next to the current website's URL in the URL bar. The button it labels, when pressed, shows information about the site.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## private_browsing_enter_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that appears when the user is not in the browser's Private Browsing mode
         and hovers over the <strong>Private Browsing</strong> icon in the browser's tray menu.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## private_browsing_exit_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that appears when the user is in the browser's Private Browsing mode
         and hovers over the <strong>Private Browsing</strong> icon in the browser's tray menu.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## bookmarks_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that appears when the user hovers over the <strong>Bookmarks</strong> icon in the browser's navigation bar. The button it labels, when pressed, opens a list view of the user's saved Bookmarks.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

## show_history_tooltip
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for the tooltip that appears when the user hovers over the down-arrow icon that appears in the URL bar upon hover. The icon it labels, when pressed, expands a list of recently visited websites in the user's History.</dd>
    <dt><strong>STRs</strong></dt>
        <dd>TBD</dd>
    <dt><strong>Expected Result</strong></dt>
        <dd>TBD</dd>
</dl>

<!--
## history_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed as the title of the History List.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## history_today
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the History List as the header for the items visited today.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## history_week
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in the History List as the header for the items visited in the last week.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## history_remove
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a tooltip that appears when a user hovers
        over an icon representing <strong>Remove From History</strong> for an individual history
        item listed in the History List.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## history_search
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed as placeholder text in the search field in the History List.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## downloads_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed as the title of the Downloads List.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## save_link
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a context menu when long-pressing on a link in a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## save_page
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a context menu when long-pressing on a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## open_in_window
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a context menu when long-pressing on a link in a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## open_in_tab
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a context menu when long-pressing on a link in a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## open_in_private_window
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a context menu when long-pressing on a link in a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## copy_link_location
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a context menu when long-pressing on a link in a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## bookmark_link
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in a context menu when long-pressing on a link in a website.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## recently_modified
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is for items that were recently modified across the app (e.g., in History, Downloads, Bookmarks, etc.).</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## new_tab
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This text is shown in the button for opening a new tab in the browser.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## close_tab
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This text is shown in the button for closing an open tab in the browser.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## new_window
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This text is shown in the button for opening a new window in the browser.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## new_private_window
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This text is shown in the button for opening a new private window in the browser.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## restore_session
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This text is shown in the button for restoring tabs that were open during the user's previous browsing session.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>

## reload_page
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This text is shown in the button for reloading the current page.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>TBD</li>
    </ol>
</dl>
-->

<!-- From the localpages.xml file -->
# localpages.xml
## private_browsing_title
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used as the title of the Private Browsing page that is opened when the <strong>Private Browsing Mode</strong>
     button from the tray is clicked.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Click on the <strong>Private Browsing Mode</strong> button in the tray.</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>The <strong>Private Browsing Mode</strong> should appear</li>
        <li>The title of the page should be <strong>Private Browsing</strong></li>
    </ol>
</dl>

## private_browsing_body
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is used as the body of the Private Browsing page that is opened when the <strong>Private Browsing Mode</strong>
     button from the tray is clicked.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>Click on the <strong>Private Browsing Mode</strong> button in the tray.</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>The <strong>Private Browsing Mode</strong> should appear</li>
        <li>The body of the page should be the string text.</li>
    </ol>
</dl>

## remove_all
<dl>
    <dt><strong>Description</strong></dt>
        <dd>This string is displayed in any button used for removing all the items in the current context.</dd>
    <dt><strong>STRs</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
    <dt><strong>Expected Result</strong></dt>
    <ol>
        <li>N/A</li>
    </ol>
</dl>