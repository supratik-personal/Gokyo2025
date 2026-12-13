# Publishing the photo story on GitHub Pages

This folder is already a Git repository (branch `main`), with nothing
committed yet. You make the first commit, then publish it. There are two
ways: **A. GitHub Desktop** (point and click) or **B. the command line**.
Both give the same result, and you can switch between them at any time.

---------------------------------------------------------------------------

## 0. One-time setup (do once per computer)

1. **Git for the command line.** GitHub Desktop has its own Git hidden
   inside it, but the command line needs *Git for Windows*:
   download from https://git-scm.com/download/win and install with the
   default options. It also installs *Git Bash* and the *Git Credential
   Manager*, which handles signing in to GitHub.

2. **Tell Git who you are** (open *Git Bash* or *PowerShell*):

   ```
   git config --global user.name  "Your Name"
   git config --global user.email "you@example.com"
   ```

   Use the e-mail address of your GitHub account, or the private
   `...@users.noreply.github.com` address shown on GitHub under
   Settings > Emails if you prefer not to publish your real address.

3. **GitHub Desktop:** File > Options > Accounts > Sign in, and under
   Git use the same name and e-mail.

---------------------------------------------------------------------------

## A. With GitHub Desktop

1. **File > Add local repository...** and choose this folder:
   `E:\PhotosVideos\Baire\Gokyo2025\SelectedStills\Gokyo2025_Web`
2. The **Changes** tab lists every file (about 350). In the box at the
   bottom left, type a summary such as `First version of the photo story`
   and click **Commit to main**.
3. Click **Publish repository** (top bar). Name: `gokyo-2025`.
   **Untick "Keep this code private"** (GitHub Pages is free only for
   public repositories), then click **Publish repository**.
   The upload of about 130 MB takes a few minutes.
4. Turn on the website - see section C.

**Later changes:** after I (or you) change files, open GitHub Desktop,
type a summary, click **Commit to main**, then **Push origin**.

---------------------------------------------------------------------------

## B. With the command line (Git Bash or PowerShell)

1. **Create an empty repository on GitHub:** github.com > **+** (top right)
   > **New repository**. Name `gokyo-2025`, **Public**, and do **not** add
   a README, .gitignore or licence (this folder already has them).
   Click **Create repository**.

2. **Go to the folder:**

   ```
   cd "E:/PhotosVideos/Baire/Gokyo2025/SelectedStills/Gokyo2025_Web"
   ```

3. **Look at what Git sees** (a good habit before every commit):

   ```
   git status
   ```

4. **Record the first version:**

   ```
   git add .
   git commit -m "First version of the photo story"
   ```

5. **Connect to GitHub and upload** (replace YOUR-USER-NAME):

   ```
   git remote add origin https://github.com/YOUR-USER-NAME/gokyo-2025.git
   git push -u origin main
   ```

   The first push opens a browser window to sign in to GitHub; after that
   Windows remembers you.

6. Turn on the website - see section C.

**Later changes** (the everyday cycle):

```
git status                          # what has changed?
git add .                           # include all changes
git commit -m "Fix captions 25 and 109"
git push                            # upload
```

Other useful commands:

```
git log --oneline                   # list of earlier versions
git diff                            # see changes not yet added
git restore index.html              # throw away uncommitted changes to a file
```

---------------------------------------------------------------------------

## C. Turn on GitHub Pages (once per repository)

1. On github.com open the repository > **Settings** > **Pages**.
2. Under *Build and deployment*: Source **Deploy from a branch**,
   Branch **main**, folder **/ (root)**, then **Save**.
3. After a minute or two the page is live at
   `https://YOUR-USER-NAME.github.io/gokyo-2025/`
   Each later push updates it within a minute or two.

Tip: a link ending in `#p87` opens directly on photo 87.

---------------------------------------------------------------------------

## D. If something goes wrong

* **"detected dubious ownership in repository"**: the folder was set up
  from another account. Run once (with your real path):
  `git config --global --add safe.directory "E:/PhotosVideos/Baire/Gokyo2025/SelectedStills/Gokyo2025_Web"`
* **"Updates were rejected because the remote contains work..."**: the
  GitHub repository was created with a README. Run
  `git pull --rebase origin main`, then `git push` again.
* **The site shows 404**: wait two minutes and reload; check that
  Settings > Pages shows branch `main`, folder `/ (root)`.
* **Photos missing on the site but fine on your computer**: GitHub is
  case-sensitive. File names in `index.html` must match exactly
  (`photos-a/001.jpg`, not `Photos-A/001.JPG`).
* **Private notes**: `SuggestedEdits.txt` and zip files are listed in
  `.gitignore`, so Git never uploads them.
