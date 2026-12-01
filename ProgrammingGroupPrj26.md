# ProgrammingGroupPrj26 — MPHY0058 Group Coursework (Part C guide)

**Deadline:** 23:59, Friday 4 December 2026 · **Part C = 20% of the mark** · Commit history and contributors are reviewed, and individual marks can be adjusted if contributions are unequal.

---

## 0. What the markers will look at

1. **The commit history on `main`.** They want many small commits with clear messages, from **every** member.
2. **The Contributors graph** (repo → Insights → Contributors). Each person must appear, and with a similar share of the work.
3. **The repo is public at the end**, and your names + GitHub usernames + the repo link are written in the report.

> ⚠️ **Live Share trap:** in a Live Share session only the *host's* commits are recorded. If you pair-program, **swap who hosts** between sessions, or the GitHub graph will show one person doing all the work.
>
> ⚠️ **Brief vs our CONTRIBUTING.md:** the brief says *commit on `main`, no branches or PRs needed, and don't commit at the same time*. For this coursework, follow the brief.

---

## 1. Person A — set up the project (do once)

Required folder layout:

```
programming-project-dream-team/
├── HeartRate_Analysis.ipynb     ← the Jupyter notebook (Problems 1 + 2)
├── Report.docx                  ← the Word report
├── data/
│   ├── heat_beat_signal.csv
│   └── video_of_finger.MOV      ← check its size first (see §5)
├── figures/                     ← created automatically by the notebook
└── README.md
```

**In VS Code (GUI way):**
1. `File → Open Folder…` → open the project folder.
2. Left sidebar → **Source Control** icon (branch symbol, `Ctrl+Shift+G`).
   - If the folder isn't a git repo yet: click **Initialize Repository**. (Ours already is.)
3. Create the notebook (`Ctrl+Shift+P` → *Create: New Jupyter Notebook*) and save it as `HeartRate_Analysis.ipynb`.
4. Create `Report.docx` in Word and save it into the folder. Create the `data` folder and put the data files in it.
5. Source Control panel → hover over **Changes** → click **+** (*Stage All Changes*).
6. Type a message, e.g. `Create Jupyter notebook, report document and data folder` → click **✓ Commit**.
7. Click **Publish Branch** / **Sync Changes**. This uploads to GitHub.

**The same in the terminal** (`` Ctrl+` ``):
```bash
git status                     # what changed?
git add .                      # stage everything
git commit -m "Create Jupyter notebook, report document and data folder"
git push                       # upload to GitHub
```

**Invite collaborators:** on github.com → repo → **Settings → Collaborators → Add people**. Each person then accepts from their email or github.com/notifications.

---

## 2. Collaborators — get the project (do once)

1. VS Code → `Ctrl+Shift+P` → **Git: Clone** → paste `https://github.com/Ozgur-lab/programming-project-dream-team.git` → choose a folder → **Open**.
2. Check your identity is set (this name is what appears in the history):
   ```bash
   git config --global user.name  "Your Name"
   git config --global user.email "the-email-on-your-GitHub-account"
   ```
   ⚠️ If the email doesn't match your GitHub account, your commits **won't count** as yours on the Contributors graph.
3. Install the Python packages:
   ```bash
   pip install numpy scipy matplotlib pandas opencv-python ipykernel
   ```

---

## 3. The daily loop (everyone, every time)

```
PULL  →  work  →  SAVE  →  STAGE  →  COMMIT (good message)  →  PUSH
```

| Step | VS Code GUI | Terminal |
|---|---|---|
| 1. Get latest | Source Control → `…` → **Pull** | `git pull` |
| 2. Work | edit notebook / Word doc, **save** (`Ctrl+S`) | — |
| 3. See changes | Source Control panel lists files | `git status`, `git diff` |
| 4. Stage | **+** next to a file | `git add <file>` |
| 5. Commit | type message → **✓ Commit** | `git commit -m "…"` |
| 6. Share | **Sync Changes** / `…` → **Push** | `git push` |

**Golden rules**
- **Always pull before you start.** Most problems come from forgetting this.
- **Tell the group chat before you edit the notebook or report, and again when you've pushed.** Git can't merge `.docx` files, and merging `.ipynb` files is painful. Only one person should edit each file at a time.
- **Commit small and often:** one logical change per commit (e.g. "add band-pass filter"), not "did everything".
- **Close Word before committing the report.** Word creates `~$Report.docx` lock files while a document is open. Add these two lines to `.gitignore` so they're never committed:
  ```
  ~$*
  .ipynb_checkpoints/
  ```

### Writing good commit messages
- Use the imperative mood, say *what* changed, and keep it under ~60 characters.
- ✅ `Add FFT heart-rate estimate for video (Problem 2)`
- ✅ `Report: write Problem 2 methods section`
- ✅ `Fix frame timestamps for variable frame rate`
- ❌ `update`, `stuff`, `final`, `final2`, `asdf`

---

## 4. Task split (fill in names + GitHub usernames)

| Person | GitHub | Main task | Second task |
|---|---|---|---|
| Ozgur Aydin (Person A) | Ozgur-lab | Problem 2 code (video) | Report: Problem 2 section |
| Michael Yang | MichaelYang-2 | | |
| Peter | peter007ee | | |
| Leo | LeoG679 | | |

Suggested areas: Problem 1 code · Problem 1 report section · Introduction + literature review (PPG, smartphone HR) · Discussion / errors / improvements · README + figures check + final zip.
**Everyone should commit to both code and report.**

---

## 5. Things that will break and how to fix them

| Problem | Fix |
|---|---|
| `rejected … fetch first` when pushing | Someone else pushed first. Run `git pull`, then `git push`. |
| Merge conflict in a `.ipynb` / `.docx` | Don't try to fix it by hand. Keep one version: `git checkout --theirs <file>` (or `--ours`), `git add`, `git commit`. Then redo your edit. Avoid this by announcing in chat (rule above). |
| `file exceeds GitHub's file size limit of 100 MB` | The video is too big for GitHub. Add `data/*.MOV` to `.gitignore`, remove it from the commit (`git rm --cached data/video_of_finger.MOV`, then commit again), and note in the README that the video comes from Moodle. It still goes in the Moodle zip. |
| Your commits show as an unknown grey user | `git config user.email` doesn't match your GitHub email (see §2). |
| Notebook "kernel not found" in VS Code | Top right of the notebook → **Select Kernel** → choose your Python 3.x. Run `pip install ipykernel` if asked. |

---

## 6. Finish line checklist

- [ ] Everyone has several meaningful commits to both code and report.
- [ ] Names, GitHub usernames and the repo link are on the report's first page.
- [ ] AI-use statement is in the report (tools + versions + where used). This is a Category 2 coursework; leaving it out counts as misconduct.
- [ ] Notebook runs top-to-bottom cleanly (**Restart & Run All**) before the final commit.
- [ ] Repo made **public**: Settings → General → Danger Zone → *Change visibility*.
- [ ] Moodle zip contains: notebook, report (PDF/Word), data + figures + generated CSVs. Download it again and check it opens.
