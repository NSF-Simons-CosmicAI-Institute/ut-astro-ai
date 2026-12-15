# AstroAI — Repository Design and Dataset Releases

This guide explains how the `AstroAI` GitHub repository is designed and how to update and publish the course datasets.

Replace `<owner>` everywhere with the GitHub account or organization that owns the repo.

---

## 0. Design

### What the course needs

| Need | Requirement |
|---|---|
| R1 | Show interactive demo pages inside Canvas using `<iframe>`. This needs a public HTTPS URL. |
| R2 | Let notebooks (Colab) download datasets with no login. This also needs a public URL. One file is about 1 GB, and there are up to about 300 students. |
| R3 | Survive a change of owner (TA → professor or a course organization) with little rework. |

### Repository layout

```
<owner>/AstroAI   (public)
├── index.html                    landing page: demo list + dataset links
├── demos/*.html                  interactive demos  → served by GitHub Pages
├── datasets/HW2, HW6/            archive copy (large files in Git LFS); NOT published on the site
├── .github/workflows/pages.yml   builds and deploys the site
├── .gitattributes                Git LFS rules: *.npz *.gz *.zip *.pdf
└── Releases: hw2-v1, hw6-v1, …   the dataset files students download
```

### GitHub plan needed (for Pages)

The demo site uses GitHub Pages. Whether the owner's GitHub plan supports Pages depends on whether the repo is public or private:

| Repo visibility | Owner | Plan needed for Pages | Cost |
|---|---|---|---|
| **Public (current)** | any personal account or organization | **GitHub Free** | $0 |
| Private | personal account | GitHub Pro | $4/month |
| Private | organization | GitHub Team or Enterprise | free for verified teachers through [GitHub Education](https://education.github.com/teachers) |

- Keep the repo **public**. It contains only demos and datasets that are already public, so Pages works on any plan, including after a transfer.
- If the repo is made private on a plan without Pages, **GitHub unpublishes the site**. The Canvas iframes and landing page links will stop working until the repo is made public again or the plan is upgraded.
- Release downloads don't depend on the plan, but they are only public while the repo is public.

### Known trade-offs

- **The Pages URL changes with the owner and does not redirect.** `https://<owner>.github.io/AstroAI/` changes on transfer, while repo and release URLs do redirect. A custom domain on Pages avoids having to update Canvas iframes.
- **Repo history keeps old files.** The 51.5 MB `.gz` and the `.npz` stay in history/LFS storage. That's fine within the limits; only deleting and recreating the repo frees that space.

---

## 1. How it is organized

| Piece | Where | Who uses it |
|---|---|---|
| Demos + landing page | GitHub Pages: `https://<owner>.github.io/AstroAI/` | Canvas iframes, students |
| Datasets | GitHub **Releases**, one per assignment | Notebooks (`wget` / `pd.read_csv`) |
| Archive copy of datasets | `datasets/HWx/` in the repo (large files in Git LFS) | Staff only |

Each assignment has its own release, tagged `hw<N>-v<version>`:

```
https://github.com/<owner>/AstroAI/releases/download/hw2-v1/zoo2MainSpecz.csv.gz
https://github.com/<owner>/AstroAI/releases/download/hw6-v1/class_labels.csv
                                                    └─tag─┘ └──file name──┘
```

- File names must be unique **within** a release. Two different releases can both contain a file named `class_labels.csv`.
- Each file can be up to **2 GiB**. There is no bandwidth limit on release downloads.
- The landing page fills in `<owner>` automatically each time it is deployed. You don't need to edit it after a transfer.

---

## 2. One-time setup

1. Install the GitHub CLI: <https://cli.github.com>
2. Sign in:
   ```bash
   gh auth login -h github.com -p https -w -s workflow
   gh auth status            # confirm the right account is active
   ```
3. Clone the repo **without** downloading the 1 GB LFS file:
   ```bash
   GIT_LFS_SKIP_SMUDGE=1 gh repo clone <owner>/AstroAI
   cd AstroAI
   ```

### First time after the repo is transferred to you

```bash
gh workflow run pages.yml -R <owner>/AstroAI     # redeploy so the links use the new owner
gh run watch -R <owner>/AstroAI
```
Then check two things:
- The repo is still **Public** (Settings → General → Danger Zone). If it is private, Pages needs a paid plan; see "GitHub plan needed" above.
- **Settings → Pages → Source** is set to **GitHub Actions**. The site will be at `https://<owner>.github.io/AstroAI/`. The old `ericlee-ucb.github.io` address stops working, so update any Canvas iframes.

---

## 3. Common tasks

All commands are run from inside the `AstroAI` folder. Add `-R <owner>/AstroAI` if you run them from elsewhere.

### A. See what is published
```bash
gh release list
gh release view hw2-v1                 # lists the files in the release, with sizes
```
On the web: `https://github.com/<owner>/AstroAI/releases`

### B. Replace a file but keep the same URL
Use this for small corrections, so notebooks don't need to change.
```bash
gh release upload hw6-v1 path/to/class_labels.csv --clobber
```
The local file name must match the existing file name exactly.

### C. Add a file to an existing release
```bash
gh release upload hw2-v1 path/to/new_file.csv
```

### D. Remove a file from a release
```bash
gh release delete-asset hw2-v1 old_file.csv
```

### E. Create a release for a new assignment
```bash
gh release create hw7-v1 path/to/HW7/* \
  --title "HW7 datasets" \
  --notes "Short description of the files"
```
Then add the links to the landing page (see section 4).

### F. Publish a new version without breaking old links
Use this when the data changes in a way that would affect results. The old version stays available.
```bash
gh release create hw6-v2 path/to/HW6/* --title "HW6 datasets v2" --notes "What changed"
```
Point notebooks and `index.html` at `hw6-v2`. You can delete `hw6-v1` later with `gh release delete hw6-v1`.

### Using the web instead of the command line
**Releases → Draft a new release** (or **Edit** on an existing release). Choose a tag, for example `hw7-v1`, drag in the files, then click **Publish release**.

---

## 4. Update the landing page

Dataset links are in `index.html` under `<h2>Datasets</h2>`. Copy an existing line and change the tag and file name:

```html
<li><span class="n">HW7</span><a href="https://github.com/__OWNER__/AstroAI/releases/download/hw7-v1/data.csv">Description</a><span class="z">12 MB</span></li>
```

Keep `__OWNER__` exactly as written. The deploy replaces it with the owner's name.

```bash
git add index.html
git commit -m "Add HW7 dataset links"
git push                                     # automatically redeploys the site
gh run watch
```

---

## 5. Archive copy in the repo (optional)

Files over 100 MB, plus `*.npz`, `*.gz`, `*.zip` and `*.pdf`, are stored with **Git LFS**. Storage is 10 GiB and download bandwidth is 10 GiB per month.

```bash
mkdir -p datasets/HW7 && cp /path/to/files/* datasets/HW7/
git add datasets/HW7
git lfs status          # large files should show "(LFS: …)"
git commit -m "Archive HW7 datasets" && git push
```

- **Students should always download from the Release, never from the repo.** Repo/LFS downloads count against the 10 GiB monthly bandwidth limit.
- Keep **Settings → General → Archives → "Include Git LFS objects in archives" turned off.**

---

## 6. Check that it worked

```bash
URL="https://github.com/<owner>/AstroAI/releases/download/hw7-v1/data.csv"
curl -sIL "$URL" | grep -iE '^HTTP|content-length' | tail -2     # expect HTTP/2 200 and the file size
```
Or open the link in a private browser window. It should download without asking you to sign in.

**In a notebook:**
```python
OWNER = "<owner>"
REL = f"https://github.com/{OWNER}/AstroAI/releases/download"
df = pd.read_csv(f"{REL}/hw6-v1/class_labels.csv")
!wget -q -nc {REL}/hw2-v1/images_gz_6k.npz
```

---

## 7. Quick reference

| Task | Command |
|---|---|
| List releases | `gh release list` |
| Show files in a release | `gh release view hw2-v1` |
| Replace a file (same URL) | `gh release upload hw2-v1 FILE --clobber` |
| Add a file | `gh release upload hw2-v1 FILE` |
| Delete a file | `gh release delete-asset hw2-v1 NAME` |
| New assignment | `gh release create hw7-v1 FILES… --title "…"` |
| New version | `gh release create hw6-v2 FILES… --title "…"` |
| Delete a release | `gh release delete hw6-v1` |
| Redeploy the site | `gh workflow run pages.yml && gh run watch` |
| Download counts | `gh api repos/<owner>/AstroAI/releases --jq '.[] \| .tag_name as $t \| .assets[] \| "\($t)/\(.name) \(.download_count)"'` |
