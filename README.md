# My website

Built with [Hugo](https://gohugo.io) and published free on GitHub Pages.
Every time you save a change on github.com, the site rebuilds itself and goes live within a few minutes.

---

## Publish a new post (about 5 minutes, all in your browser)

1. On github.com, open this repository and go to **content → posts**.
2. Click **Add file → Create new file**.
3. In the name box, type a folder name and file name together, for example:
   `core-inflation/index.md`
   (Typing the `/` creates the folder. Use lowercase words and dashes: this becomes the post's web address.)
4. Paste this template and fill it in:

   ```
   ---
   title: "What's driving core inflation"
   date: 2026-12-01
   summary: "One or two sentences that appear on the homepage and in link previews."
   image: chart.png
   imageAlt: "Line chart of core PCE inflation since 2019"
   caption: "Source: BEA. Chart: Your Name."
   ---

   Your post text here. Leave a blank line between paragraphs.
   ```

5. Click **Commit changes**.
6. Open your new folder (**content → posts → core-inflation**), click **Add file → Upload files**, and drag in `chart.png` (any other charts for the post go here too). Click **Commit changes**.

That's it. Your post appears at the top of the Posts page within about 2–5 minutes. To put it on the homepage too, make it the Featured post (see the first tip).
To watch progress, open the **Actions** tab: a green check means the site is live.

**Tips**
- **Featured post on the homepage:** add the line `featured: true` between the `---` lines of the post you want there. It stays when you publish newer posts. To feature a different one, move the line to that post. If several posts have it, the newest of them shows; if none do, your newest post shows.
- The Posts page lists everything newest first, with the newest shown big. A date in the future won't show until that day.
- No chart? Just leave out the `image`, `imageAlt` and `caption` lines.
- More charts inside the text: upload them to the same folder and write `![What the chart shows](second-chart.png)`.
- Formatting: `**bold**`, `*italic*`, `## Heading`, `> quote`, `[link text](https://...)`.
- Fix a typo: open the file, click the pencil icon, edit, **Commit changes**.
- Delete a post: open its folder, click the file → **⋯ → Delete file** (do the same for its images).
- Images: export charts around 1600px wide as PNG or JPG; keep each file under ~1 MB.

---

## Edit everything else

| To change… | Edit this file |
|---|---|
| Your name, headline, intro, email, LinkedIn, accent color | `hugo.toml` |
| About page (bio, focus, toolkit, education, photo) | `content/about.md` |
| Personal page (intro, optional photo) | `content/personal/_index.md` |
| A panel on the Personal page (TTRPGs, Podcasts, Books; Photos is hidden for now) | its file in `content/personal/` |
| A picture or blurb for a podcast, book or game (pictures default to the official artwork and covers) | that item in `content/personal/podcasts.md`, `books.md` or `ttrpgs.md` (how-to at the top of each file) |
| Add a panel | Copy a file in `content/personal/`, rename it, and change its `title`, `weight` (position), `summary` and `image` |
| Your resume | Upload a new `static/resume.pdf` (same name replaces the old one) |
| Your photos | Upload to `static/images/`, then write `images/your-file.jpg` in the page's `photo:` line |

The text between the `---` lines at the top of a file is settings; keep the quotes and the indentation as they are.
Everything below the second `---` is the page's main text.

## First-time setup (once)

1. Create a new **public** repository on GitHub and upload all of these files to it (keep the folder structure, including the hidden `.github` folder).
2. In the repository go to **Settings → Pages**, and under **Build and deployment → Source** choose **GitHub Actions**.
3. Open the **Actions** tab and wait for the green check. Your site is at `https://<your-username>.github.io/<repository-name>/`
   (name the repository `<your-username>.github.io` to get `https://<your-username>.github.io/`).
4. Optional, custom domain: **Settings → Pages → Custom domain**, then follow GitHub's instructions for your domain registrar.
