# Cole Lacey: Digital Portfolio (ENC 3241)

Plain HTML and CSS, with no frameworks and no build step. Every page shares `css/styles.css`.

```
index.html          Home / About Me
instructions.html   Project 1: Fried Chicken Recipe (linked from Projects, not the top menu)
proposal.html       Project 4: Research proposal (Fear on Cue)
projects.html       Fools Fate + Hotel Pluto
private/resume.html Resume + cover letter + video. UNENCRYPTED, git-ignored
css/styles.css      All styling (palette and contrast notes are at the top)
images/             Photos, Figure 1, favicon (add headshot.jpg here)
files/              Downloadable PDFs
```

## 1. Preview locally

Open `index.html` in a browser. Or, from this folder, run:

```
python -m http.server 8000
```

Then visit http://localhost:8000.

## 2. Password-protect the resume page (StatiCrypt)

`private/resume.html` contains your phone number, so it is never published as-is.
StatiCrypt encrypts it into `resume.html` in the site root. Visitors see a password box,
and the page decrypts in the browser.

From this folder (requires Node.js):

```
npx staticrypt private/resume.html -d . --short --template-title "Resume & Cover Letter" --template-instructions "Enter the password to view Cole Lacey's resume and cover letter."
```

* StatiCrypt asks for a password. Choose one and remember it.
* This writes an encrypted `resume.html` next to `index.html`, so the menu links now work.
* **Re-run this command every time you edit `private/resume.html`.**
* Put the password in your Canvas submission comment so your instructor can grade the page.

## 3. Publish with GitHub Pages

1. On GitHub, create a new repository named exactly `YOUR-USERNAME.github.io`.
   A public repo works on a free account. That's safe, because `.gitignore` keeps `private/` out.
2. From this folder, run:
   ```
   git init
   git add .
   git status        # confirm private/ is NOT listed
   git commit -m "Digital portfolio"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
   git push -u origin main
   ```
3. On GitHub, open the repo's **Settings > Pages**. Set **Source** to *Deploy from a branch*,
   **Branch** to `main`, and the folder to `/ (root)`. Then click **Save**.
4. After a minute or two, the site is live at `https://YOUR-USERNAME.github.io`.

## 4. Before you submit

- [ ] Open the live URL in a private/incognito window
- [ ] Click every menu item from every page
- [ ] Unlock the resume page with the password
- [ ] Check the site on your phone
- [ ] Submit the live URL (not a GitHub repo link) and put the password in the comment

## Adding things later

* **Headshot:** save it as `images/headshot.jpg` (square, about 400x400 px). It replaces the "CL" badge automatically.
* **Intro video:** in `private/resume.html`, find the `VIDEO:` comment and follow its steps. Then re-run StatiCrypt.
* **Fools Fate playable embed:** in `projects.html`, find the `PLAYABLE BUILD:` comment.
* **Menu changes:** the header menu is copied into each page. If you add a page, add its link to the menu in every file.
