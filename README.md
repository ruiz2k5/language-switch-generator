# Language Switch Generator

A browser-based tool that combines multiple Storyline SCORM packages (one per language) into a single multi-language SCORM package with a language-selection launcher.

Everything runs client-side. Files are processed in the visitor's browser and nothing is uploaded to a server.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `logo.png` | Default logo placed in the generated launcher |
| `bg.jpg` | Default background placed in the generated launcher |

Keep all three files in the same folder.

## How it works

1. **Upload zips (optional):** Drop one or more SCORM zips, or skip and add rows by hand on the next step.
2. **Review languages:**
   - A language is guessed from each filename. Override it with the dropdown, or choose **Custom...** to type your own code (becomes the folder name) and display label (shown in the launcher dropdown).
   - **+ Add row** adds a blank row. **+ Add zips** adds more zips. Use **Choose zip** on a row to attach a zip to it.
   - A row with no zip is a launcher entry only; its folder will not be in the package.
   - Mark one row as **primary** (it must have a zip) and pick a course title. Optionally upload a custom logo.
3. **Process:** The packages are merged in the browser.
4. **Download:** Save the combined SCORM package.

## What the output contains

- `<code>/` folder for each language zip (its contents, with any single top-level folder unwrapped)
- Root files from the primary language (for example `imsmanifest.xml`), edited so that:
  - `<file>` entries are removed from resources
  - `index_lms.html` is renamed to `index.html` in resource hrefs
  - the course title is set
  - SCORM 2004 items get an `imsss:sequencing` block (choice and flow enabled, tracked, completion and objectives set by content)
- A launcher: `index.html`, `style.css`, `logo.png`, `bg.jpg`. Its dropdown lists only the languages you selected and links to `<code>/index_lms.html`.

Only SCORM 1.2 and 2004 packages are supported. xAPI and AICC packages are rejected. Language codes may contain only letters, numbers, hyphens and underscores.

## Hosting

This is a static site: no build step and no backend.

1. Upload the folder to any static host (GitHub Pages, Netlify, Vercel, S3, your own web server).
2. Serve it over `http` or `https`. Opening `index.html` directly from disk (`file://`) blocks loading `logo.png` and `bg.jpg`, so the launcher falls back to plain placeholder images.

### GitHub Pages

In the repository settings, go to **Pages**, choose the branch and the root folder, and save.

## Dependencies

- [JSZip 3.10.1](https://stuk.github.io/jszip/) is loaded from cdnjs in the `<script src>` tag near the bottom of `index.html`. To run without the CDN, download `jszip.min.js`, add it to the folder, and point that tag at it.

## Notes

- Large batches can exhaust browser memory. If processing fails, try 3-5 languages at a time.
- This version has no sign-in. If the site must be restricted, protect it at the hosting level or add your own authentication.
- The Download button uses a standard browser download. The `claude.use("downloads")` call in the code is only for the claude.ai artifact viewer and is skipped on a normal site.

## Customizing

- Course title presets: `COURSE_TITLES` in `index.html`.
- Languages, filename spellings and launcher labels: `LANGS` and `LAUNCHER_OPTIONS`.
- Launcher page and styles: `launcherHtml()` and `LAUNCHER_CSS`.
