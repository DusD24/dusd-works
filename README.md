# DusD Works

The studio homepage for [DusD Works](https://dusd24.github.io/dusd-works/), featuring Cluckworks (iPhone and iPad on the App Store, Fire tablets, and a desktop edition in development) and the browser builds of IdleCombat and Dangolf. Use a local static server to preview the site.

Game entries live in `index.html`. Add prototypes to the In development section, and store links to the Get Cluckworks section. The dedicated Cluckworks support page lives at `support/`, and the original homepage `#support` link forwards there. The Cluckworks privacy policy lives at `cluckworks/privacy/` and is the URL the app stores use, so keep it in step with `docs/privacy/` in the Cluckworks repo. The old Cluckworks Pages site (browser play and the Fire APK) went down when that repo went private, so don't link it.

## Cluckworks release claims

The December 8 update uses the [iOS 2.0 listing](https://apps.apple.com/us/app/cluckworks/id6834824377), build 27 from Cluckworks commit `4ec87ede75e49247b3d0f1a14ccb2967d6b2ed86`, and the [Fire listing](https://www.amazon.com/gp/product/B0HQV93D66). The free Home Farm has five plots, 14 Builder building types and 18 goods. The full-world figure in the listing is 70 building types, including the story-built Siege Works, and 65 goods. These totals describe the content in the game. Check the actual purchase sections and release state for what is on sale per platform.

The homepage gameplay images and social card use the iOS 2.0 App Store screenshot and creative exports. When a release changes the game, check the homepage counts and pack availability, support steps, privacy policy, screenshots, and Open Graph metadata against the shipped build and live stores.

## Publish after preview approval

1. Create the public `DusD24/dusd-works` repository and push the reviewed `main` branch.
2. In **Settings → Pages**, choose **Deploy from a branch → main → /(root)** and enforce HTTPS. Check the resulting project URL, the gameplay images, social preview image, store links, support redirect and privacy policy.
3. In [Search Console](https://search.google.com/search-console), add `https://dusd24.github.io/dusd-works/` as a URL-prefix property. Commit the downloaded HTML verification file unchanged at the repository root, confirm it is public, and keep it deployed. Verify ownership, then run URL Inspection and request indexing.
4. In [Play Console](https://play.google.com/console), save the same URL under **Account details** and send the verification request if the account offers it. If the Search Console owner uses a different Google account, approve the request in **Search Console → Settings → Associations**. Confirm completion in Play Console. The website and support fields under **Store settings → Store listing contact details** are separate from account verification. Keep the existing Cluckworks app privacy URL.
5. Add store links only after confirming the direct listings while signed out.

If a custom domain is selected later, attach it to the studio project's Pages settings, update the canonical and social metadata, and reverify the address with Google. Test the old studio URL and the existing game URLs before updating developer profiles.
