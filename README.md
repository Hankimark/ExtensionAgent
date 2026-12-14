# ExtensionAgent

A collection of third-party browser extensions, stored as downloaded from their official stores.

## Layout

```
extensions/
  <extension-slug>/
    <version>/
      package/   original store package (.crx / .xpi) plus a plain .zip copy
      source/    the unpacked package contents (manifest.json at the top level)
```

The `.zip` in `package/` is the same archive as the original package. A `.crx` has its Chrome header removed; an `.xpi` is already a zip, so only the extension changes. The `source/` folder can be loaded directly with "Load unpacked" (Chrome) or "Load Temporary Add-on" (Firefox).

## Extensions

| Extension | Version | Browser | Store ID | Source |
|---|---|---|---|---|
| [Zero.inc: Connect Your Professional Network to your CRM](extensions/zeroinc-connect/2.15.6) | 2.15.6 | Chrome (MV3) | `hnkgdhehofgpjcobgckaofmlgimichim` | [Chrome Web Store](https://chromewebstore.google.com/detail/zeroinc-connect-your-prof/hnkgdhehofgpjcobgckaofmlgimichim) |
| [UniLogin](extensions/unilogin/0.5.16) | 0.5.16 | Firefox (MV3, min 140) | `extension@unilogin.app` | [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/unilogin/) |

Downloaded 2026-12-14.
