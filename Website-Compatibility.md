- [View filed GitHub issues with the label `label:compatibility`](https://github.com/MozillaReality/FirefoxReality/issues?utf8=✓&q=label%3Abrowser-firefox-reality)
- [File a Firefox Reality-tagged issue on WebCompat](https://mzl.la/fxr) (https://mzl.la/fxr)
- [WebCompat.com](https://webcompat.com/)
    - [Guide to Contributing](https://webcompat.com/contributors/report-bug)
    - [Source code for WebCompat Reporter browser extensions](https://github.com/webcompat/webcompat-reporter-extensions#readme)
        - Browser extensions for Chrome, Firefox, Opera, and Safari that allow users to click on a button in the browser chrome to report a web compatibility issue at [WebCompat.com](https://webcompat.com/issues/new).
- [View triaged Firefox Reality (`label:browser-firefox-reality`) issues reported via WebCompat.com](https://github.com/webcompat/web-bugs/issues?utf8=✓&q=label%3Abrowser-firefox-reality)

# VR, mobile, and desktop user-agent presentation

Many websites present different versions of their content depending on the type of device the site believes it is interacting with. Sites typically [infer the user's device type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Browser_detection_using_the_user_agent) based on the [string in the `User-Agent` HTTP request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent), which is a short piece of text passed by the browser to the web server with every HTTP request. (See [Firefox's default `User-Agent` values](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent/Firefox).)

- Visit this page to determine the `User-Agent` sent from your browser: http://my-user-agent.com/
- Visit this page to determine the [`navigator.userAgent`]https://developer.mozilla.org/en-US/docs/Web/API/NavigatorID/userAgent) exposed to web pages in JavaScript: https://webxr.sh/info

By default, Firefox Reality presents a `User-Agent` string which identifies it as running on a device with VR capabilities. However, some sites may incorrectly present their content in this mode. Firefox Reality allows you to quickly swap between `User-Agent` strings that correspond to desktop, mobile, or VR versions of the browser, as follows:

1. Go to **Settings**.
2. Choose **Display Options**.
3. Choose an option from the **User-Agent Mode** setting.

The page will reload with the chosen user agent.

![Screenshot of setting user agent mode](images/settings-ua-mode.jpg)

# `User-Agent` Overrides

When users report a site that requires a specific `User-Agent` string, including sites that require presentation as a non-Mozilla browser, these are incorporated into a list of `User-Agent` overrides in the Firefox Reality browser.

The overrides can be found in the source of the codebase in JSON format at [`app/src/main/assets/userAgentOverride.json`](https://github.com/MozillaReality/FirefoxReality/blob/master/app/src/main/assets/userAgentOverride.json). The first key -> value pair in each entry is a [SHA-512 hash](https://en.wikipedia.org/wiki/Secure_Hash_Algorithms) of the domain to which the UA override applies -> `User-Agent` override string to use for that domain.

> **Tip:** You can generate a hash for a sitename in a bash shell thus:
>    
>    echo -n 'example.com' | shasum -a 512
>    
> Or you can use [this online hash generator](https://emn178.github.io/online-tools/sha512.html).

If Firefox Reality encounters a URL that matches https://cdn.delight-vr.com/, it will look up in the override list for an origin, traversing any subdomains, that matches the origin. In other words, a URL request for `cdn.delight-vr.com` (hash: `1bf3eb69b1c904a7327d0cb068aee987bb9ab8d79f5a63cc6dc6b961571a5952d745f5f64f3c40c65560aa8a864e5581aca7f7d6f699daaa77951a4097489180`) will use the `User-Agent` override value for `delight-vr.com` (hash: `14628752378ac2ca5e38083aca63f468e55cdf13a56c075dd6ac8e444dd1d29bdab58f737730c8309a84acf2d21d582cf8e32136d255e2171b09fb861fc19a10`) if `cdn.delight-vr.com` does not appear in the override list.
