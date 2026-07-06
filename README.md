# Millicent — a life, so far 🌿

My personal biography site. Rough days, good times, dreams.

## Host it free on GitHub Pages (5 minutes)

1. Create a new repository on GitHub — name it anything, e.g. `my-story`
   (or name it `YOURUSERNAME.github.io` to get the cleanest URL).
2. Upload everything in this folder — `index.html`, `README.md`, and the whole
   `assets/` folder. Easiest way: on the repo page click **Add file → Upload files**,
   drag the folder contents in, and commit.
3. Go to **Settings → Pages**.
4. Under "Build and deployment", set Source to **Deploy from a branch**,
   choose the `main` branch and `/ (root)` folder, then Save.
5. Wait a minute or two. Your site will be live at:
   `https://YOURUSERNAME.github.io/my-story/`

## Editing it

Everything lives in one file: `index.html`.
- Text: search for the words you want to change and type over them.
- Photo captions: look for `class="cap"`.
- Colours: at the top of the file inside `:root { ... }`.
- Add a photo: drop it in `assets/`, copy any `<figure class="snap">` block,
  and change the filename.

## Notes

- Videos are `.mp4` files served straight from the repo — GitHub handles files
  this size fine.
- The site works with no build step: pure HTML + CSS + a few lines of JS.
