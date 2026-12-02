# Updating the site

Every push to `main` re-renders and republishes the site automatically (about 1–2 minutes). Watch progress under the repo's **Actions** tab.

## Preview locally

```powershell
quarto preview
```

(If `quarto` isn't on your PATH, use the copy bundled with RStudio:
`& "C:\Program Files\RStudio\resources\app\bin\quarto\bin\quarto.exe" preview`.)

The browser reloads on every save of `index.qmd`.

## Common edits

- **New CV:** save it over `files/cv.pdf` (keep the name so links don't break).
- **New paper:** in `index.qmd`, copy a `::: {.paper}` block under *Publications* or *Work in Progress* and edit title, coauthors, abstract and links. Paper PDFs can go in `files/` and be linked as `files/<name>.pdf`.
- **Moving a paper to published:** cut its block from *Work in Progress* and paste it under *Publications*.
- **Teaching, awards, talks:** add a line to the matching `::: {.dated}` list, newest first:
  `- [2027]{.when} [Description]{}`
- **New photo:** replace `images/photo.jpg` (portrait, about 480×600 px, under 100 KB).
- **Navbar or footer:** edit `_quarto.yml`.
- **Colours or fonts:** edit `theme.scss`.

## Publish

```powershell
git add -A
git commit -m "Update site"
git push
```
