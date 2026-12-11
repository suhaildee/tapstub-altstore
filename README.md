# TapStub AltStore source

Test builds of the TapStub iPhone app, served as an [AltStore](https://altstore.io) source.

## Add the source

In AltStore, open **Sources**, tap **+**, and paste:

```
https://raw.githubusercontent.com/suhaildee/tapstub-altstore/main/source.json
```

TapStub then shows up in the source and can be installed or updated from there.

## What's in here

| Path | What it is |
| --- | --- |
| `source.json` | The AltStore source: app details and the list of builds |
| `icon.png` | App icon shown in AltStore |
| `builds/` | Unsigned `.ipa` files, one per build (`TapStub-<version>-<build>.ipa`) |

## Adding a new build

1. Build the `.ipa` with the **iOS sideload** workflow in the app repo.
2. Put it in `builds/` as `TapStub-<version>-<build>.ipa`.
3. In `source.json`, add a new entry at the top of `versions` and update the top-level `version`, `versionDate`, `downloadURL` and `size` to match.

The app code lives in a separate private repo. This repo only holds the builds.
