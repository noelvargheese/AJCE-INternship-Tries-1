# Git Commands Compilation - Noel Vargheese Portfolio

## Session Overview
All Git operations performed for setting up the portfolio repository with branches for HTML and CSS design.

---

## 1. CONFIGURATION COMMANDS

### Set Global Username
```bash
git config --global user.name "noelvargheese"
```
**Output**: Configuration saved globally

### Set Global Email
```bash
git config --global user.email "noelavargheese@gmail.com"
```
**Output**: Configuration saved globally

### Verify Username
```bash
git config --global user.name
```
**Output**: `noelvargheese`

### Verify Email
```bash
git config --global user.email
```
**Output**: `noelavargheese@gmail.com`

---

## 2. REPOSITORY SETUP

### Clone Remote Repository
```bash
git clone https://github.com/noelvargheese/AJCE-INternship-Tries-1.git
```
**Output**: Cloned into 'AJCE-INternship-Tries-1' directory
- Objects: 3
- Status: Successfully cloned

### Check Repository Status
```bash
git status
```
**Output**: Showed modified files and current branch state

---

## 3. MAIN BRANCH - README UPDATE

### Stage All Changes
```bash
git add .
```
**Output**: Files staged for commit

### Commit Changes
```bash
git commit -m "Update README.md"
```
**Output**: 
- Commit hash: `65c6c44`
- 1 file changed, 1 insertion

### Push to Remote
```bash
git push
```
**Output**: Triggered GitHub authentication; changes uploaded

---

## 4. HTML BRANCH - Resume Page

### Create and Switch to HTML Branch
```bash
git checkout -b html
```
**Output**: Switched to new branch 'html'

### Stage HTML File
```bash
git add index.html
```
**Output**: index.html staged

### Commit HTML Page
```bash
git commit -m "Add resume HTML page"
```
**Output**:
- Commit hash: `7a4580a`
- 1 file changed, 183 insertions
- File created: index.html

### Push HTML Branch with Upstream Tracking
```bash
git push -u origin html
```
**Output**:
- New branch created on remote: html -> html
- Upstream tracking set
- Branch is up to date with origin/html
- Pull request URL: https://github.com/noelvargheese/AJCE-INternship-Tries-1/pull/new/html

---

## 5. DESIGN BRANCH - CSS Styling

### Create and Switch to Design Branch
```bash
git checkout -b design
```
**Output**: Switched to new branch 'design'

### Stage CSS File
```bash
git add style.css
```
**Output**: style.css staged

### Commit CSS Design
```bash
git commit -m "Add enigmatic, elegant & barbaric CSS design"
```
**Output**:
- Commit hash: `8f1c4c4`
- 1 file changed, 584 insertions
- File created: style.css (comprehensive design system)

### Push Design Branch with Upstream Tracking
```bash
git push -u origin design
```
**Output**:
- New branch created on remote: design -> design
- Upstream tracking set
- Branch is up to date with origin/design
- Pull request URL: https://github.com/noelvargheese/AJCE-INternship-Tries-1/pull/new/design

---

## Branch Structure

```
main (primary branch)
├── commit: Update README.md (65c6c44)
│
├── html branch
│   └── commit: Add resume HTML page (7a4580a)
│
└── design branch
    └── commit: Add enigmatic, elegant & barbaric CSS design (8f1c4c4)
```

---

## Files Created/Modified

| File | Branch | Status | Changes |
|------|--------|--------|---------|
| README.md | main | Modified | 1 insertion |
| index.html | html | Created | 183 insertions |
| style.css | design | Created | 584 insertions |

---

## Repository URLs

- **Main Repository**: https://github.com/noelvargheese/AJCE-INternship-Tries-1
- **HTML Branch PR**: https://github.com/noelvargheese/AJCE-INternship-Tries-1/pull/new/html
- **Design Branch PR**: https://github.com/noelvargheese/AJCE-INternship-Tries-1/pull/new/design

---

## Key Statistics

- **Total Commits**: 3 major commits
- **Total Lines Added**: 768 lines
- **Branches Created**: 2 (html, design)
- **Configuration**: Global Git user set
- **Status**: All branches tracked and pushed to remote

---

## Next Steps

1. Review pull requests on GitHub
2. Merge branches when ready (html branch first, then design)
3. Test the portfolio in a browser
4. Deploy if needed

