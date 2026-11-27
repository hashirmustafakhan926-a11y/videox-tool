# VideoX Tools

A responsive video utility website with:
- Upload-based video compression (MP4 output)
- Upload-based conversion to MP4, WEBM, MOV, or MP3 audio
- YouTube public thumbnail preview/open tool (not video downloading)
- Express backend, upload validation, rate limiting, and temporary-file cleanup
- AdSense placeholder areas

## Run locally
1. Install Node.js 18 or newer.
2. In this folder run `npm install`.
3. Run `npm start`.
4. Open `http://localhost:3000`.

FFmpeg is bundled through `ffmpeg-static`. Video processing uses CPU and memory; large files may take time.

## Before publishing
- Deploy to a Node.js host that supports persistent temporary disk and FFmpeg binaries.
- Set upload limits and concurrency according to your hosting plan. This starter allows 250 MB per file.
- Set up HTTPS and a custom domain.
- Replace `hello@example.com` with a real contact address.
- Rewrite Privacy and Terms pages to match your actual service, hosting, cookies, retention, and applicable law.
- Add a `robots.txt` and a real sitemap before SEO launch.
- Add monitoring, automated cleanup for abandoned files, malware/abuse controls, and backups as appropriate.
- Do not advertise unlimited/free processing unless your hosting plan can support it.

## Google AdSense
AdSense approval is not guaranteed. Before applying, publish original useful content, working tools, privacy policy, terms, contact/about information, and comply with Google's current publisher policies. A new domain and thin utility-only site may not be approved.
After approval, use the exact script and ad unit code supplied by AdSense:
1. Add the AdSense script in the `<head>` of `public/index.html`.
2. Replace the two `.ad-slot` placeholders with the exact responsive ad unit code.
3. Verify ownership and ads.txt requirements in your AdSense account. Do not click your own ads or encourage others to click them.

## Important
This project intentionally does not download YouTube videos. The thumbnail tool only displays the public thumbnail image. Only process content you own or have permission to use.
