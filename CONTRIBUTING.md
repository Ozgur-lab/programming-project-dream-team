# How we work

## Pair programming (real time) — VS Code Live Share
- **Host:** click **Live Share** in the VS Code status bar (bottom left) → sign in with GitHub → the invite link is copied. Paste it in the group chat.
- **Guests:** click the link → it opens in VS Code (or the browser, no install needed) → you're editing the host's files live, with shared terminal and debugger if the host allows it.
- Rotate **driver** (typing) and **navigator** (reviewing/thinking) every ~25 min.
- Only the host commits during a session — mention co-authors in the commit:
  ```
  Co-authored-by: Name <github-email>
  ```

## Async work — branches + pull requests
1. `git pull` on `main` before starting.
2. `git checkout -b yourname/short-feature-name`
3. Commit small, push, open a Pull Request.
4. At least **one teammate reviews** before merging. Nobody pushes straight to `main`.
