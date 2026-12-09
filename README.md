# tamersalah235-dot.github.io

This repository serves the root of `https://tamersalah235-dot.github.io/`. It exists for one reason: the
Android app **Deutsch Übung** (`com.tamersalah235.deutschuebung`) needs its Digital Asset Links file at the
domain root, not inside the app's own repository.

    .well-known/assetlinks.json

`.nojekyll` is required so GitHub Pages publishes the dot-folder instead of dropping it during the Jekyll build.

The app itself lives in [tamersalah235-dot/deutsch-uebung](https://github.com/tamersalah235-dot/deutsch-uebung)
and is published at https://tamersalah235-dot.github.io/deutsch-uebung/

## Fingerprints

`assetlinks.json` currently lists the **upload key** certificate:

    EB:FB:47:97:CE:CE:28:24:32:CD:FE:70:20:73:96:F7:BF:8A:39:5C:11:9A:DB:9D:DF:1F:56:66:39:C6:9D:72

**After the first upload to Google Play, a second fingerprint must be added to the same list.** Play App
Signing re-signs the app with Google's own app signing key, so the copy people install from Play is signed
with a different certificate than the bundle we upload. Take the SHA-256 of the *App signing key
certificate* from Play Console → Release → Setup → App integrity and add it to
`sha256_cert_fingerprints`, keeping the upload key one too. Without it the installed app opens with the
browser bar instead of as a Trusted Web Activity.
