# Priča dana — Serbian stories

A static Serbian graded-reader. It keeps the original five-page reading experience, word lookup, saved vocabulary, calendar, and light/dark theme.

## Run it

Open `index.html` in a browser, or enable GitHub Pages with **Settings → Pages → Build and deployment → GitHub Actions**. The included workflow deploys the site on pushes to `main`.

## Create a story with ChatGPT (no API or AI backend)

1. Open the site and choose a date, CEFR level (A1–C2), and optionally add a story idea.
2. Select **Open ChatGPT to generate story**.
3. Ask ChatGPT to return the requested JSON only.
4. Copy the JSON response into **Import ChatGPT JSON**, then import it.

A story contains a title and exactly five pages, each with five Serbian sentences and English translations. Imported stories are stored in this browser's local storage.

## Persistence and backups

The browser stores imported stories, saved words, progress, and theme locally. This survives normal browser restarts on the same browser/device, but it is not cross-device storage and can be cleared with browser data.

Use **Export backup** to download a JSON snapshot containing imported stories and saved vocabulary. To preserve it in GitHub without adding a backend: open **Actions → Deploy site and optionally save a browser backup → Run workflow**, paste the full exported JSON into the optional **backup_json** field, and run it. The workflow validates the JSON and commits it as `backups/browser-backup.json`. You can also commit the downloaded file manually. The page itself does not write to GitHub directly.

## Why there is no automatic daily GitHub sync

GitHub Pages is static hosting. A scheduled GitHub Action cannot see this browser's local storage, and a static page must not contain a personal GitHub token. Therefore this version has no automatic cron sync. The included GitHub Actions workflow only builds/deploys the site. A secure authenticated sync would require an additional user-authorized GitHub integration or a small backend; neither is included because this project deliberately avoids an AI/backend service.

## Import format

```json
{
  "date": "2027-01-01",
  "level": "A1",
  "title": { "sr": "Naslov priče", "en": "Story title" },
  "pages": [
    [
      { "sr": "Serbian sentence.", "en": "English sentence." }
    ]
  ]
}
```

The `pages` array must contain five arrays, each with five `{ "sr", "en" }` objects. The example above is abbreviated; supply all 25 sentence pairs.
