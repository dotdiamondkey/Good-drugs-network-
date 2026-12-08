# The Good Drugs Network — free starter app

This is a first, local-first Progressive Web App (PWA) prototype branded with the supplied logo.

## What works in this prototype
- Mobile-friendly home page and episode library
- Add an episode title and description
- Upload an audio file, video file, or both
- Play the uploaded media in the browser
- Download the selected media file
- Mark episodes as saved and keep episode files in this browser's IndexedDB
- Cache the app shell for repeat/offline opening after the first successful visit
- Install as a PWA on supported phones/browsers

## Important limitations
This is a prototype, not yet a public podcast service:
- Episodes are saved only in the browser/device where they were uploaded.
- There is no creator login, listener accounts, cloud database, shared catalog, or admin permissions yet.
- Browser storage is limited and can be cleared by the browser/device.
- Offline availability of large media depends on the browser retaining local storage.
- The file download extension is a suggested extension; use MP3 for audio and MP4 for video for broad compatibility.
- A PWA can be added to a phone's home screen, but App Store / Play Store publication is a separate step.

## Run locally
For service-worker/PWA features, serve this folder over HTTPS or localhost. Opening index.html directly as a file will not enable service workers.

## Free deployment using Cloudflare Pages
1. Create a free Cloudflare account.
2. Create a GitHub repository and upload the contents of this folder (not the containing ZIP).
3. In Cloudflare Pages, choose **Create a project** → **Connect to Git** and select the repository.
4. For a plain static site, leave the build command empty and set the output directory to `/` (or the repository root, depending on the setup screen).
5. Deploy. Cloudflare will provide an HTTPS address.
6. Open that address on iPhone Safari or Android Chrome. Use the browser's Add to Home Screen / Install option.

## Next build stage
Connect a private creator login and cloud database/storage (for example Supabase), then replace local-only episode records with shared online episode records. Set storage access policies so only the owner/admin can upload, and public listeners can read published episodes.
