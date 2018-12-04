## Pre-Release Quality Criteria
Outstanding [open crashes (4)](https://github.com/mozillareality/firefoxreality/issues?q=is%3Aissue+is%3Aopen+crash+label%3A%22crash+%F0%9F%94%A5%22):
1. [#843](https://github.com/MozillaReality/FirefoxReality/issues/843) `Crash in CustomKeyboard on Android P`
2. [#810](https://github.com/MozillaReality/FirefoxReality/issues/810) `Crash on start up with Go`
3. [#732](https://github.com/MozillaReality/FirefoxReality/issues/732) `FxR Crash in java.lang.NullPointerException: at org.mozilla.gecko.GeckoSystemStateListener.prefersReducedMotion(GeckoSystemStateListener.java)`
4. [#810](https://github.com/MozillaReality/FirefoxReality/issues/651) `Infinite restart loop on startup crashes`

<hr>

## Release Procedure

1. [x] **@cvan** (In Progress) Test for possible regressions from old **[v1.0.1 APKs](https://github.com/MozillaReality/FirefoxReality/releases/tag/1.0.1)** on Oculus Go. (Context: [Recent user review for FxR v1.1 on Go](https://user-images.githubusercontent.com/203725/49262236-767bd280-f3fa-11e8-8896-19ff737cb38f.png))
2. [x] **@larsbergstrom** Create a new Git tag for `1.1e` ([compare `1.1d...master`](https://github.com/MozillaReality/FirefoxReality/compare/1.1d...master)) for the [GitHub Releases](https://github.com/mozillareality/firefoxreality/releases):

    ```sh
    git fetch --all
    git checkout master
    git tag 1.1e
    git push --tags
    ```

3. [x] **@larsbergstrom**/**@bluemarvin** Test https://github.com/MozillaReality/FirefoxReality/compare/1.0.1...1.1e
4. [x] **@larsbergstrom** Once Taskcluster builds are completed, publish signed APKs for `1.1e` to app stores

    1. [x] **@larsbergstrom** Publish `1.1e` to Oculus Store
    2. [x] **@larsbergstrom** Publish `1.1e` to Google Play Store _(blocked on Taskcluster signing)_
    3. [x] **@larsbergstrom** Publish `1.1e` to VIVEPORT

5. [x] **@bluemarvin** Update Wiki page, [Release notes for version 1.1](https://github.com/MozillaReality/FirefoxReality/wiki/Release-notes-for-version-1.1#all-commits-between-101-and-11d) with new additions from [`1.1d...master`](https://github.com/MozillaReality/FirefoxReality/compare/1.1d...master)
6. [x] **@caseyyee** Merge [ContentFeed PR #175](https://github.com/MozillaReality/ContentFeed/pull/175) content for new content from Keiichi, et. al.
7. [x] **@cvan** Open follow-up PRs for UI + UX fixes (for minVersion 1.1, carousel navigation, scrolling, Info accordions, etc.) for https://dev.webxr.today/
8. [x] **@cvan** (Next up) Test merged PRs (auto-deployed from `master`) on staging: https://dev.webxr.today/
9. [x] **@cvan** (Next up) Once QA tested, publish changes to prod: https://webxr.today/
10. [x] **@avrignaud** Publish blog post ([edit](https://mozillareality.ghost.io/ghost/#/editor/5bfc4a0c39991900bf0240b4)) on [blog.mozvr.com](https://blog.mozvr.com/p/f6da10c6-ce67-41a0-b2c7-f2705b4f4c61/)
11. [ ] **@larsberg** Reach out to SUMO team for adding docs for new 1.1 features and bug fixes (example: [video controls](https://github.com/MozillaReality/FirefoxReality/issues/791))
12. [ ] **@caseyyee** Add more curated YouTube 360 videos (from [this Google Doc](https://docs.google.com/document/d/1084cKs7Na47skM__Qi4IiIHgrXo9xQbOSeSv8kNLyQg/edit#))

<hr>

## Post-Launch Tasks
1. [x] **@cvan** File Bugzilla bug for Randall to fix GV UA for non-document requests: [Bug 1511281](https://bugzilla.mozilla.org/show_bug.cgi?id=1511281)
2. [ ] Add more manual acceptance testing user flows: https://github.com/MozillaReality/FirefoxReality/wiki/QA-Checklist
3. [ ] File outstanding [GitHub issues](https://github.com/MozillaReality/FirefoxReality/issues): TLS/HSTS/Self-Signed Certs bugs (test with badssl.com), etc.
4. [ ] WebCompat [issues with Vimeo](https://github.com/MozillaReality/FirefoxReality/issues/841)
5. [ ] WebCompat [issues with YouTube](https://github.com/MozillaReality/FirefoxReality/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Acompatibility+youtube+)
6. [ ] WebCompat [issues with Facebook360](https://github.com/MozillaReality/FirefoxReality/issues/841)
7. [ ] **@cvan** Contact DelightVR (see [changelog](https://delight-vr.com/documentation/changelog/)) re: UA + WebCompat issues (**@cvan** to email **@avrignaud** to connect)
8. [ ] Fill out Wiki for [Media Playback](https://github.com/MozillaReality/FirefoxReality/wiki/Media-Playback)
9. [ ] Fill out Wiki for [FAQ](https://github.com/MozillaReality/FirefoxReality/wiki/FAQ)
10. [ ] Fill out Wiki for [Credits](https://github.com/MozillaReality/FirefoxReality/wiki/Credits)
11. [ ] **@caseyyee** Test [`?mozVideoProjection` values](https://github.com/MozillaReality/FirefoxReality/blob/a9da13e7a43/app/src/common/shared/org/mozilla/vrbrowser/ui/widgets/VideoProjectionMenuWidget.java#L133); comment on findings in Firefox Reality [issue #792](https://github.com/MozillaReality/FirefoxReality/issues/792)

<!-- TODO: Adapt from https://mozilla-mobile.github.io/android-components/contributing/release-checklist -->