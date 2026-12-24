# rafelspilman.github.io
poems

A portable two-page literary website, made with plain HTML and CSS. Fonts and images are included. No framework, JavaScript, OpenAI service, build step, API key or subscription is needed.

## Preview
Open `index.html` from this folder in a browser or serve the folder as a static site. All internal links and assets use relative paths.

## Make this a GitHub Pages site
1. Create a repository (for a free GitHub account, select Public), e.g. `rafelspilman.github.io` if your username is rafelspilman, or use your actual username followed by `.github.io`.
2. Put the entire contents of this folder into the repository root, preserving the archive/ and assets/ subfolders.
3. In repository Settings → Pages choose Deploy from a branch, select main and / (root), and save.
4. Verify rafelspilman.com under your personal GitHub settings → Pages before adding that custom domain under the repository's Pages settings. GitHub will supply a TXT record for verification. Follow its current instructions for DNS.
5. Enable Enforce HTTPS when GitHub offers it.

## Adding poems
Edit `archive/index.html`. Remove the empty-state paragraph. Copy the commented example below it for each new poem; an article contains the title and one paragraph per stanza, with HTML line breaks for verse lines. Preserve line breaks and punctuation. Commit your change and GitHub Pages will redeploy it.

The archive is intentionally empty until approved poems are added. Avoid publicly posting any poem you wish to submit as previously unpublished work to literary journals. Git history can retain older versions.

## Files
- index.html — home
- archive/index.html — archive
- style.css — shared typography and responsive layout
- assets/ — monogram, photograph, local typefaces and typeface license
- .nojekyll — direct static publishing without Jekyll

The Cormorant Garamond font license is included in assets/.
