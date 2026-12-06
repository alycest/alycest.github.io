# Squirly Jekyll website

This is the complete **single-page** website split into editable Jekyll section files. No local Git or Ruby installation is required if GitHub Pages builds the site from a branch.

## Where to edit

| Change | File |
| --- | --- |
| Main greeting and hero | `_includes/home.html` |
| About copy | `_includes/about.html` |
| Comedy video | `_includes/comedy.html` |
| **Gig dates, venues, links** | **`_data/gigs.yml`** |
| Podcast copy / Spotify | `_includes/podcast.html` |
| Booking email | `_includes/bookings.html` (both `mailto:` and visible text) |
| Navigation | `_includes/navigation.html` |
| Footer | `_includes/footer.html` |
| Colours and layout | `css/main.css` |
| Photographs | `assets/` |

`_includes/gigs.html` automatically reads `_data/gigs.yml`. Add another block to the YAML list for a new show. Use spaces, not tabs. Keep ticket URLs inside double quotes.

## Safe publishing to GitHub

1. Back up your existing repository using **Code > Download ZIP**.
2. For safest testing, create a **new branch** from `main` named `jekyll-redesign` in the GitHub branch dropdown.
3. Upload the **contents** of this ZIP to that branch, preserving paths. GitHub's web uploader can upload a dragged folder; alternatively create paths using **Add file > Create new file** (e.g. `_includes/home.html`) and paste their contents. Upload the two JPGs into `assets/`.
4. **Do not delete an existing `CNAME` file.** Keep the repository's custom-domain settings. If `.nojekyll` exists, remove it **in the test branch** so Jekyll can process includes.
5. Inspect the branch files. To preview Jekyll-rendered output, either use a local Jekyll installation or publish the test branch via a separate Pages setup; do not switch the live Pages branch merely to preview. A GitHub pull request can show code differences but does not automatically preview the website.
6. When satisfied, open a pull request from `jekyll-redesign` into `main` and merge it. Confirm **Settings > Pages** uses **Deploy from a branch**, the expected branch (`main`) and `/(root)`, if that matches the existing setup.
7. Open the live website and check photos, scrolling navigation, video, Spotify, ticket buttons and booking email. If the site fails, use GitHub's commit history to revert the merge.

## Notes

- The file `index.html` has YAML front matter so GitHub Pages processes its Liquid `{% include %}` tags. Opening `index.html` directly from Windows will **not** render the sections; it must be built by Jekyll.
- The ticket links were supplied by the website owner; show times were not supplied and are not invented.
- The Chumming Up copy is proposed promotional text, not a verified Spotify show description.
- Confirm `hello@squirly.com.au` is an active mailbox before publishing.
- The existing CSS and JavaScript from the old website can be left untouched during the first deployment. This version uses `css/main.css` and does not require JavaScript.
- GitHub Pages may be configured for GitHub Actions rather than branch publishing. If so, review the existing workflow before replacing it; these instructions assume the branch/Jekyll publishing mode.
