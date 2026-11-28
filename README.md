# Portfolio — Nsereko Kayongo Julius

Plain HTML/CSS/JS. No build step, no framework. The only external request is Google Fonts.

```
index.html          the whole site
assets/resume.pdf   "Download CV" button
assets/photo.jpg    your portrait (add it — about 800×1000, portrait crop)
```

## Preview locally
```
cd ~/Desktop/portfolio && python3 -m http.server 8000
# open http://localhost:8000
```

## Publish free

**GitHub Pages** (URL: `https://nsereko-kayongo-julius.github.io`)
1. Create a public repo named exactly `nsereko-kayongo-julius.github.io`.
2. `git init && git add . && git commit -m "portfolio" && git branch -M main`
3. `git remote add origin git@github.com:nsereko-kayongo-julius/nsereko-kayongo-julius.github.io.git && git push -u origin main`
4. Repo → Settings → Pages → Source: `main` / root. Live in about a minute.

**Cloudflare Pages** (faster CDN, free custom domain SSL)
dash.cloudflare.com → Workers & Pages → Create → Pages → upload this folder (or connect the GitHub repo). No build command, output directory `/`.

## Edit
- Text: search `index.html` for the sentence and change it.
- Colours: the `:root` block at the top of the `<style>` (light) and the two dark blocks under it.
- Rotating "I build …" phrases: `var roles = [...]` in the script at the bottom.
