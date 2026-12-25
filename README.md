# Bartek16194 | Mods & Tools

Website: https://bartek16194.github.io/

## Editing projects

Open `index.html` and find `const projects =` (or `const projects=`). Each object describes one project. Its position in the array determines its order within a category.

| Field | Meaning |
| --- | --- |
| `title` | Project name |
| `description` | English description |
| `cat` | `dcs`, `other` or `tools` |
| `image` | Local image path, such as `assets/orlik.png`. Omit this field for no image. |
| `repo` | Repository name under Bartek16194, without the full GitHub URL |
| `releases` | `true` shows the Downloads link to the repository Releases page |
| `forum` | Full ED Forum URL. Omit it to hide the button. |
| `disabled` | `true` replaces the project/download buttons with In development. The forum button stays active. Set to `false` or remove it when the project is released, and add `repo`. |

Example:

```json
{
  "title": "Example Mod",
  "cat": "dcs",
  "repo": "Example-Mod",
  "description": "A short factual description in English.",
  "image": "assets/example.png",
  "releases": true
}
```

Keep commas between project objects. Use double quotes around text. Do not use em dashes in website copy.

## Images

Upload images to `assets/`, then set the matching `image` path. Use stable local files rather than temporary Discord CDN links. Do not rename a GIF to PNG; retain the actual image format when adding new files. Existing browsers detect the format of the current supplied images.

The general image fit is controlled by `.graphic img` in the `<style>` section. `object-fit: cover` fills the frame and crops excess image area. `contain` displays the whole image with free space around it. The Iskra image has its own CSS rule containing `TS-11 Iskra`.

## Header and footer

Search for `discord.com/invite` or `buymeacoffee.com` in `index.html`. Each link appears in the header and footer, so update both occurrences.

## Preview and publish

1. Download or clone this repository into a folder separate from any aircraft module.
2. Open `index.html` in a browser to preview local changes.
3. When ready, commit and push changes to `main` using GitHub Desktop, or edit the file on GitHub with the pencil button and Commit changes.
4. For images on GitHub, open the `assets` folder, choose Add file > Upload files and commit.
5. GitHub Pages publishes `main` automatically. Check the Actions tab for the pages build and deployment result. Refresh the website after deployment; use Ctrl+F5 if the browser shows an older copy.

The website contains only static files. No package installation or build command is required. Aircraft packages stay in the individual project releases.
