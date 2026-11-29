# ModelBench – Learn UML by Doing

An interactive, single-page study website about **Software Modeling and UML** for the Software Engineering course.
No build step, no frameworks, no dependencies. Open it, or host it free on GitHub Pages.

**Live demo:** `https://<your-username>.github.io/<repo-name>/`

## What is inside

| Module | Type | Interactive lab |
|---|---|---|
| Use Case | Behavioral | Click a use case to open its specification card (include / extend / generalization) |
| Package | Structural | Change a package and see which packages are affected |
| Class | Structural | Switch Association / Aggregation / Composition and see the Java code |
| Sequence | Behavioral | Step-by-step message player with an `opt [hasPrerequisite]` toggle |
| State | Behavioral | Traffic-light simulator with timer and vehicle-sensor events |
| Activity | Behavioral | Fork / join workflow tracer with guard checkboxes |

Every module has three tabs: **Tutorial** (what, components, how it works, diagram), **Lab** (hands-on) and **Analysis** (pitfalls, comparison tables, real-world use). The home page explains what software modeling is, why it matters, and which diagram to use when.

Features: dark mode, responsive layout, keyboard-friendly, inline SVG diagrams (no images to load).

## Project structure

```
index.html   page shell
styles.css   design system (light + dark)
app.js       content, SVG diagrams, labs, hash router
README.md
```

## Run locally

Double-click `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on GitHub Pages

1. Create a new repository and upload these four files to the root (or run `git init`, `git add .`, `git commit`, `git push`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://<username>.github.io/<repo>/`.

## Customize

* Add or edit module text in the `M` array in `app.js`.
* Change colors in the `:root` variables at the top of `styles.css`.

## Credits

Course material: Lethbridge & Laganière, *Object-Oriented Software Engineering: Practical Software Development using UML and Java*.
Prepared by **Imran Hossen** (ID: IT24063), Dept. of ICT, Mawlana Bhashani Science & Technology University.

---

### বাংলায় সংক্ষেপে

এটি সফটওয়্যার মডেলিং ও UML নিয়ে একটি ইন্টারঅ্যাকটিভ স্টাটিক ওয়েবসাইট। কোনো ইনস্টলেশন লাগে না। GitHub-এ ফাইলগুলো আপলোড করে **Settings → Pages → Deploy from a branch → main / root** দিলেই সাইট লাইভ হয়ে যাবে।
