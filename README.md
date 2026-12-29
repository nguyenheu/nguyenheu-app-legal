# Personal App Legal Pages

Public privacy, terms, and support pages for apps published by the personal developer account `nguyenheu`.

**Source of truth:** this repository. GitHub Pages serves the files from the `main` branch root at <https://nguyenheu.github.io/nguyenheu-app-legal/>.

## Published URLs

| App | Privacy policy | Support | Terms / EULA |
| --- | --- | --- | --- |
| Cueva | <https://nguyenheu.github.io/nguyenheu-app-legal/apps/cueva/privacy-policy.html> | <https://nguyenheu.github.io/nguyenheu-app-legal/apps/cueva/support.html> | [Apple Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/) |
| VOXA AI | <https://nguyenheu.github.io/nguyenheu-app-legal/apps/voxa-ai/privacy-policy.html> | <https://nguyenheu.github.io/nguyenheu-app-legal/apps/voxa-ai/support.html> | [Custom EULA snapshot](https://nguyenheu.github.io/nguyenheu-app-legal/terms/voxa-ai-eula.txt) |
| Fresh Food AI | <https://nguyenheu.github.io/nguyenheu-app-legal/apps/freshfoodai/privacy-policy.html> | <https://nguyenheu.github.io/nguyenheu-app-legal/apps/freshfoodai/support.html> | [Apple Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/) |

Each app has its own policy and App Store privacy declaration. Reuse wording only when it describes the actual practices of every app that uses it. The VOXA custom EULA is also configured separately in App Store Connect; keep the ASC text aligned with the snapshot here.

## Repository layout

- `apps/<app-slug>/index.html` — app landing page
- `apps/<app-slug>/privacy-policy.html` — app-specific privacy policy
- `apps/<app-slug>/support.html` — app-specific support page
- `terms/` — app-specific custom EULA or terms source files
- `index.html` — public directory for all app legal pages

## Legacy URL repositories

`nguyenheu/voxaai-legal` and `nguyenheu/cueva-legal` are compatibility redirect repositories. They are not sources of legal content. Existing App Store Connect records and previously shipped app versions can still use those URLs, so keep the redirect pages available while those references remain in use. Make legal edits in this repository, then update each app's code and App Store Connect metadata on its own release schedule.

## Adding an app

1. Add a folder under `apps/` with that app's landing, privacy, and support pages.
2. Add its canonical URLs to the public directory and this table.
3. Point the app's in-app links and App Store Connect metadata to the canonical URLs.
4. Review that app's App Privacy declaration independently against its app code and SDK behavior.
5. If the app needs custom terms, add the source under `terms/` and maintain the corresponding App Store Connect agreement separately.
