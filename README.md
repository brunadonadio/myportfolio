# Bruna Donadio · Portfolio

A single-page portfolio. Everything lives in `index.html`. There is no build step and nothing to install.

## Publish with GitHub Pages

1. Create a new repository on GitHub (for example `portfolio`, or `<your-username>.github.io` to have the site at the root address).
2. Upload `index.html`, the `images` folder, `.nojekyll` and this `README.md` to the root of the repository.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
5. After a minute or two, the site is live at `https://<your-username>.github.io/<repository-name>/`.

`.nojekyll` tells GitHub Pages to serve the files as they are. It is empty on purpose.

## Editing the content

Open `index.html` and find the block that starts with `CONTENT: edit everything the site says here.` near the top of the script. All text is there:

| What | Where |
| --- | --- |
| Name, email, LinkedIn, location | `SITE` |
| Resume link | `SITE.resumeUrl`: add the PDF to the repository (for example `resume.pdf`) and set `resumeUrl: "resume.pdf"`. A Resume line then appears in Contact. |
| Projects and case studies | `PROJECTS` (one object per project; `sections` holds the case study) |
| Research list | `RESEARCH_INTRO`, `RESEARCH` |

The opening text and the About section are written directly in the `Hero` and `About` functions further down.

Each case study has its own link, based on the project `id`: `#lynce`, `#lesson-study`, `#aurora`, `#ai-tinkery`, `#memory-heist`.

## Images

`images/` holds screenshots of the three live prototypes (Lynce Paths, AI Tinkery, Memory Heist). To change one, replace the file with another image of the same name, or point the project's `image` field in `PROJECTS` to a new file.

## What the page loads

- Fonts: Bricolage Grotesque (headings) and Atkinson Hyperlegible Next (body text) from Google Fonts.
- Scripts: React 18.3.1 and ReactDOM from cdnjs, and htm 3.1.1 from unpkg.

The page needs an internet connection to load these, which GitHub Pages visitors always have.
