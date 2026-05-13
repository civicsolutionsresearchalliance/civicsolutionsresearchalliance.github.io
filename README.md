# csra.uk — Jekyll Site

Hosted on GitHub Pages. Automatically builds and deploys on every commit to `main`.

## Editing the site

All content is in Markdown files. Edit directly in the GitHub web UI — no local setup needed.

| File | What it controls |
|------|-----------------|
| `index.md` | Homepage — hero text, how it works, partner list |
| `_config.yml` | Site title, email, URL |
| `assets/css/main.css` | All styles |

## Adding a new town partner

Open `index.md` and add a new partner card inside the `.partner-grid` div:

```html
<a href="https://[town]voice.org.uk" class="partner-card">
  <span class="town">Town Name</span>
  <span class="name">Town Voice</span>
</a>
```

## Custom domain (csra.uk)

1. In this repo: Settings → Pages → Custom domain → enter `csra.uk`
2. GitHub will create a `CNAME` file automatically
3. At your DNS registrar, add these A records pointing to GitHub Pages:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

## Local development (optional)

```bash
gem install bundler jekyll
bundle exec jekyll serve
```
