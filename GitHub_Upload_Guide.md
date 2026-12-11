# Upload guide: repository `SCT_DA_1`

I have **not** published anything to GitHub. You need to do the upload yourself. Pick Option A (easiest) or Option B.

Before you start: open `README.md` and `Sales_Analysis_Report.docx` and replace **[Your Name]** / **[YOUR NAME]** with your real name.

## Option A - GitHub website (no installs)
1. Sign in at https://github.com (create a free account if needed).
2. Click the **+** icon (top right) > **New repository**.
3. Repository name: `SCT_DA_1`. Description: `SkillCraft Data Analyst Internship - Task 01: Excel Sales Dashboard`.
4. Choose **Public**. Tick **Add a README file**? **No** (we already have one). Click **Create repository**.
5. On the empty repository page click **uploading an existing file**.
6. Unzip `Complete_Project.zip` on your computer. Open the `SCT_DA_1` folder inside.
7. Select everything inside that folder (the files **and** the `data`, `screenshots`, `docs` folders) and drag them into the browser. Folders upload with their contents when dragged.
8. Wait for the progress bars to finish. In "Commit changes" type: `Add Task 01 Excel sales dashboard project`. Click **Commit changes**.
9. Refresh the page. Check that README.md displays and the screenshot shows. If the image is missing, confirm `screenshots/Dashboard_Screenshot.png` exists.
10. Copy the repository link from the address bar for your LinkedIn post and internship submission.

## Option B - VS Code + Git
1. Install **Git** (https://git-scm.com) and **VS Code** (https://code.visualstudio.com). Restart VS Code.
2. Create the empty repository on GitHub as in Option A steps 2-4 and copy its URL (e.g. `https://github.com/YOUR-USERNAME/SCT_DA_1.git`).
3. Unzip `Complete_Project.zip`. In VS Code: **File > Open Folder** and choose the `SCT_DA_1` folder.
4. Open the terminal: **Terminal > New Terminal**. Run these commands one at a time:
```
git init
git add .
git commit -m "Add Task 01 Excel sales dashboard project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/SCT_DA_1.git
git push -u origin main
```
5. If asked to sign in, follow the browser prompt. If Git says it does not know who you are, run `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`, then repeat the commit.
6. Refresh your repository page and check the files.

## After uploading - checklist
- [ ] README renders with the screenshot
- [ ] `Excel_Sales_Dashboard.xlsx` downloads and opens
- [ ] Repository is **Public** (Settings > General > scroll to Danger Zone shows visibility)
- [ ] Add topics (gear icon next to About): `excel`, `data-analysis`, `dashboard`, `internship`
