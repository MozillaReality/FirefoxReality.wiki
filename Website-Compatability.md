- [View filed GitHub issues with the label `compatibility`](https://github.com/MozillaReality/FirefoxReality/labels/compatibility)
- [File a Firefox Reality-tagged issue on WebCompat](https://mzl.la/fxr) (https://mzl.la/fxr)
- [WebCompat.com](https://webcompat.com/)
    - [Guide to Contributing](https://webcompat.com/contributors/report-bug)
    - [Source code for WebCompat Reporter browser extensions](https://github.com/webcompat/webcompat-reporter-extensions#readme)
        - Browser extensions for Chrome, Firefox, Opera, and Safari that allow users to click on a button in the browser chrome to report a web compatibility issue at [WebCompat.com](https://webcompat.com/issues/new).
- [View Firefox Reality-tagged issues reported via WebCompat.com](https://github.com/webcompat/web-bugs/issues?utf8=✓&q=label%3Abrowser-firefox-reality)'

# VR, mobile, and desktop user-agent presentation

Many websites present different versions of their content depending on the type of device the site believes it is interacting with. Sites typically infer the user's device type based on the _user agent string_, a short piece of text passed by the browser to the web server with every request. You can use a site like https://www.whatsmyua.info/ to echo your user agent back to you.

By default, Firefox Reality presents a user-agent string which identifies it as running on a device with VR capabilities. However, some sites may incorrectly present their content in this mode. Firefox Reality allows you to quickly swap between user agent strings that correspond to desktop, mobile, or VR versions of the browser, as follows:

1. Go to settings.
2. Choose 'Display options'
3. Choose an option from the 'User Agent Mode' setting.

The page will reload with the chosen user agent.

![Screenshot of setting user agent mode](images/settings-ua-mode.jpg)

# User-agent overrides.

When users report a site that requires a specific user-agent string, including sites that require presentation as a non-Mozilla browser, these are incorporated into a list of user-agent overrides in the browser.

The overrides can be found in the source in JSON format at https://github.com/MozillaReality/FirefoxReality/blob/master/app/src/main/assets/userAgentOverride.json. The first component in each entry is a SHA-512 hash of the domain to which the UA override applies.
> You can generate a hash for a sitename in a bash shell thus: `echo -n 'example.com' | shasum -a 512`

