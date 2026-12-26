# House of Horses

The game's page and privacy policy for House of Horses, the building game for iPhone, Mac and Android where horses do the work. GitHub Pages serves this folder as is (`.nojekyll`):

- About, with the contact (App Store Connect's support link): https://orangehour.github.io/houseofhorses/support/
- Privacy Policy: https://orangehour.github.io/houseofhorses/privacy/

The root redirects to the About page. App Store Connect links to both, so keep these two paths, and keep the contact on the About page. The privacy policy must match the App Privacy answers in App Store Connect (Data Not Collected); change both together, and update the policy's effective date.

The pages link the stylesheet as `style.css?v=N`: raise N on both pages whenever style.css changes, or a browser may pair a new page with the stylesheet it cached for the old one (GitHub Pages lets browsers keep files 10 minutes).

The game is no longer offered for download, since December 26, 2026. These pages stay up for the people who have it. The Android app was handed out from the About page: each version's signed APK is a GitHub release of this repo (tag `vX.Y.Z`, file `HouseOfHorses-X.Y.Z.apk`), now a draft, which only the repo's owner sees. To offer it again, publish the drafts, then put the download button, Earlier versions and the Android section back on the page from git history.

House of Horses is a free hobby project, provided as is, with no guarantee of any kind. Found a bug or have a question about the game? Email yuchenliu2015@gmail.com.
