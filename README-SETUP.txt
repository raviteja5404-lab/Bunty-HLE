KAGB Personal Housing Assistant — PWA package

Files:
- index.html: the uploaded HTML app with PWA metadata
- manifest.webmanifest: installable app identity and icons
- sw.js: offline cache
- icons/: app icons

Publish:
1. Upload the CONTENTS of this folder to the root of your GitHub repository (not the ZIP itself).
2. In GitHub: Settings → Pages → Deploy from a branch → main → /(root) → Save.
3. Wait until GitHub Pages shows the published HTTPS URL.
4. Open that URL in Chrome on Android.
5. Chrome menu (⋮) → Install app / Add to Home screen.

This creates an installable PWA that opens like an app and can work offline after its first successful load.
For a standalone APK, the published HTTPS URL can then be packaged using PWABuilder; APK signing/distribution is a separate step.
