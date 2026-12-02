# Editing the Trellis website with Claude

This is the setup for anyone helping edit trellisdatapartners.com. It takes about 20 minutes, once. After that, editing is just asking Claude for changes.

The site lives in a GitHub repository: https://github.com/jcowens69/Trellis. Anything pushed to its `main` branch goes live on the site within a minute or two, so read step 9 before you push.

## One-time setup

**1. Get a GitHub account and accept the invite.**
Create a free account at github.com if you don't have one. Send your GitHub username to Jeff, who adds you to the repository. You'll get an email invitation; click **Accept invitation**.

**2. Install the tools.**
- **Git:** https://git-scm.com/downloads (Windows: accept the default options. Mac: running `git --version` in Terminal offers to install it.)
- **Claude desktop app:** download from claude.ai/download, sign in, and use the **Code** tab.

**3. Tell Git who you are (once).**
Open PowerShell (Windows) or Terminal (Mac) and run these two lines with your own name and email, then, on Windows only, the third:

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.longpaths true
```

**4. Download the site (once).**
Windows:
```
git clone https://github.com/jcowens69/Trellis.git C:\Trellis
```
Mac:
```
git clone https://github.com/jcowens69/Trellis.git ~/Trellis
```
If it asks you to sign in to GitHub, a browser window opens; approve it. Keep the folder path short (don't put it inside Documents or OneDrive, where paths get long).

**5. Open the folder in Claude.**
In the Claude desktop app, open the **Code** tab and choose the `Trellis` folder. Claude automatically reads `CLAUDE.md` in that folder, which tells it how the site is built, the brand rules, and the copy rules (pricing, security wording). You don't need to explain any of that.

## Every time you edit

**6. Start by getting the latest version.**
Ask Claude "pull the latest changes", or run `git pull` in the folder. Other people (and the testimonials editor) change the site too, and skipping this is the usual cause of push errors.

**7. Ask for what you want.**
For example: "On the Law Firms page, change the first paragraph to say ...". Be specific about the page and the exact wording. For anything involving facts (prices, security claims, results), use only what Abbey has approved.

**8. Look at it before it goes live.**
Ask Claude to "start a local preview and show me the page". Check it on a desktop-width window and a phone-width window.

**9. Publish.**
Ask Claude to "commit and push". **This puts the change on the live website.** If you'd rather have someone review first, say "put this on a branch and open a pull request instead". Jeff can check it and merge it when it looks right.

## Good to know

- **Testimonials** are edited separately at https://scintillating-crisp-7f4417.netlify.app/admin (it'll move to trellisdatapartners.com/admin). Log in with GitHub. Only people with access to the repository can log in.
- **If a push is rejected** with "fetch first" or "non-fast-forward": someone else changed the site since you last pulled. Run `git pull`, then push again. Never force-push.
- **Logos for anything off the website** (LinkedIn, Canva, email): use the files ending in `-outlined.svg` in the `brand` folder. The others show the wrong font outside the website.
- **You don't need a Netlify account** to make edits. That's only for deploy settings.
- Questions about wording or claims go to Abbey before they go on the site.
