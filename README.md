# Birthday Website — photos and video attached

Website: https://plabonbarua75.github.io/BirthdayWebsite/

This updated package adds the media from the latest WhatsApp ZIP to the previously prepared birthday website package.

## Included media

- 17 unique images:
  - `photos/hero.jpg`
  - `photos/baby.png`
  - `photos/01.jpg` through `photos/15.jpg`
- 1 MP4 video:
  - `photos/reel1.mp4`

The latest WhatsApp ZIP contained 9 photos and 1 video. One of those photos is the same pink-flower photo already supplied earlier, so it is not duplicated in the public gallery. The other 8 photos have been added as `08.jpg` through `15.jpg`.

## Website changes

- Added all 8 new unique photos to the public gallery configuration.
- Connected the supplied MP4 video to the video section as `photos/reel1.mp4`.
- The single video card is centered on desktop and mobile.
- Added a gallery migration so an older browser-local gallery does not prevent newly committed public photos from appearing.
- Kept the existing birthday sections, effects, editing controls, and responsive layout.
- Kept the GitHub Pages workflow from the originally supplied repository ZIP.

## Publish to GitHub Pages

1. Open the repository: https://github.com/plabonbarua75/BirthdayWebsite/
2. Replace the root `index.html` with this package's `index.html`.
3. Upload every file in this package's `photos/` folder into the repository's `photos/` folder. Keep all filenames unchanged.
4. If the repository does not already contain `.github/workflows/static.yml`, upload the workflow from this package to that exact path.
5. Commit all changes to the `main` branch.
6. Wait for the GitHub Pages workflow to finish successfully.
7. Test the site in a private/incognito browser:
   https://plabonbarua75.github.io/BirthdayWebsite/

## Important limitation

GitHub Pages is static hosting. A browser-only upload cannot write files back into the GitHub repository. The website's Customize/Bulk Upload controls can still provide local previews, but any new media that must be visible to everyone has to be added to `photos/` and committed to GitHub.

For Bangla instructions, see `PUBLISH_BN.txt`.
