MALAWI STUDY HUB — ANDROID-READY PWA PACKAGE v0.2

This is a Progressive Web App (PWA) package prepared for Android packaging.
It is NOT an APK yet.

Included:
- index.html: working front-end prototype
- manifest.webmanifest: PWA metadata and app icons
- sw.js: offline caching service worker
- icons/: 192px, 512px and maskable app icons
- README.txt: these instructions

NEXT STEPS TO CREATE AN APK
1. Host the complete contents of this folder at a public HTTPS website. A local file:// address is not sufficient.
2. Open PWABuilder.com and enter the HTTPS address of the hosted app.
3. Review the PWA validation report and fix any reported issues.
4. Choose Package for stores, then Generate Package under Android.
5. Choose the Android package option intended for direct testing/sharing, and select a signing option. Keep the signing key and credentials private and backed up.
6. Download the generated package ZIP and extract the APK.
7. Test the APK on your own Android device before sharing it.

IMPORTANT
- A signed APK is needed for normal installation. Keep the signing key secure; never send passwords or key files to other people.
- PWABuilder requires a publicly reachable HTTPS PWA and a valid web manifest.
- The app's lessons are demonstration content, not verified official Malawi curriculum materials.
- This prototype currently stores progress locally on one browser/device. It has no accounts, cloud database or multi-device sync.
- The PWA's service worker works only when hosted on HTTPS (or localhost); opening index.html directly as a file will not enable service-worker caching.
- Publishing on Google Play is a separate process and has separate developer-account and review requirements.
