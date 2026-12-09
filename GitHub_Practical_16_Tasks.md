# Library Management System – GitHub Practical (16 Tasks)

# Task 1: Create a GitHub Repository

**GitHub Work:**

1. GitHub website open ki.
2. New Repository par click kiya.
3. Repository name `library-management-system` enter kiya.
4. Visibility Public select ki.
5. Create Repository par click kiya.

**Purpose:** GitHub par project store karne ke liye repository create ki.

---

# Task 2: Clone Repository and Create Files

**Git Bash Commands:**

```bash
mkdir lms
git clone https://github.com/ishika219/library-management-system.git lms
cd lms
touch index.html books.html members.html README.md
```

**Command Explanation:**
- `mkdir lms` – New folder create karta hai.
- `git clone` – GitHub repository ko computer mein copy karta hai.
- `cd lms` – LMS folder ke andar jaata hai.
- `touch` – New files create karta hai.

**VS Code Work:**

VS Code mein `lms` folder open kiya aur HTML files edit karne ke liye ready ki.

**index.html – Main Homepage Code**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Library Management System</title>
</head>
<body>
    <h1>Library Management System</h1>
    <p>Welcome to the Library Management System.</p>
</body>
</html>
```

**Explanation:** Ye project ka main homepage hai. Ismein website ka title, heading aur welcome message display hota hai.

---

# Task 3: Create .gitignore File

**Git Bash Command:**

```bash
touch .gitignore
```

**VS Code Code – .gitignore**

```gitignore
node_modules/
.env
*.log
.DS_Store
```

**Explanation:** `.gitignore` file mein un files aur folders ke names likhte hain jinhe Git tracking mein include nahi karna hota.

---

# Task 4: Add and Commit Initial Files

**Git Bash Commands:**

```bash
git add .
git commit -m "Initial project setup"
```

**Command Explanation:**
- `git add .` – All files staging area mein add karta hai.
- `git commit` – Changes ka record save karta hai.

**Purpose:** Initial project files ko Git mein save kiya.

---

# Task 5: Create Feature Books Branch

**Git Bash Command:**

```bash
git checkout -b feature-books
```

**Explanation:** Book management feature ke liye new branch create ki aur us branch par switch kiya.

---

# Task 6: Add Book Management Feature

**VS Code Work:**

VS Code mein `books.html` open karke book management ka code add kiya.

**books.html Code:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Books</title>
</head>
<body>
    <h1>Book Management</h1>

    <h2>Available Books</h2>
    <ul>
        <li>HTML Basics</li>
        <li>CSS Fundamentals</li>
        <li>JavaScript Programming</li>
    </ul>
</body>
</html>
```

**Explanation:** Is page par library ki available books ki list display hoti hai.

**Git Bash Commands:**

```bash
git add books.html
git commit -m "Added book management feature"
git push -u origin feature-books
```

**Command Explanation:**
- `git add books.html` – Books file staging mein add karta hai.
- `git commit` – Books feature save karta hai.
- `git push` – Feature branch GitHub par upload karta hai.

---

# Task 7: Create Feature Members Branch

**Git Bash Commands:**

```bash
git checkout main
git checkout -b feature-members
```

**Explanation:**
- `git checkout main` – Main branch par switch karta hai.
- `git checkout -b feature-members` – Members feature ke liye new branch create karta hai.

---

# Task 8: Add Member Management Feature

**VS Code Work:**

VS Code mein `members.html` open karke members ka code add kiya.

**members.html Code:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Members</title>
</head>
<body>
    <h1>Library Members</h1>

    <ul>
        <li>Member 1</li>
        <li>Member 2</li>
        <li>Member 3</li>
    </ul>
</body>
</html>
```

**Explanation:** Is page par library members ki list display hoti hai.

**Git Bash Commands:**

```bash
git add members.html
git commit -m "Added member management feature"
git push -u origin feature-members
```

**Explanation:** Members page ke changes commit karke GitHub par push kiye.

---

# Task 9: Merge Feature Branches into Main

**Git Bash Commands:**

```bash
git checkout main
git merge feature-books
git merge feature-members
```

**Explanation:**
- `git checkout main` – Main branch par switch kiya.
- `git merge feature-books` – Books branch ke changes main mein merge kiye.
- `git merge feature-members` – Members branch ke changes main mein merge kiye.

**Purpose:** Dono features ko main project mein combine kiya.

---

# Task 10: Push Main Branch to GitHub

**Git Bash Command:**

```bash
git push origin main
```

**Explanation:** Main branch ke latest changes GitHub repository par upload kiye.

---

# Task 11: Create Pull Request and Review

**Git Bash Commands:**

```bash
git checkout main
git checkout -b feature-pr
git push -u origin feature-pr
```

**GitHub Work:**

1. GitHub repository open ki.
2. Pull requests tab par click kiya.
3. New pull request select kiya.
4. Base branch `main` select ki.
5. Compare branch `feature-pr` select ki.
6. Create pull request par click kiya.
7. Pull Request ko review kiya.

**Explanation:** Pull Request ka use changes ko main branch mein merge karne se pehle review karne ke liye hota hai.

---

# Task 12: Create Issues and Add Labels

**GitHub Work:**

1. Repository mein Issues tab open kiya.
2. New Issue par click kiya.
3. Issue title aur description enter ki.
4. Issue create kiya.
5. Issue par suitable labels add kiye.

**Explanation:** Issues ka use project ke bugs, tasks aur improvements ko track karne ke liye hota hai.

---

# Task 13: Create Milestone and GitHub Project

**GitHub Work:**

1. GitHub repository mein milestone create kiya.
2. Related issues ko milestone ke saath link kiya.
3. GitHub Projects mein project board create kiya.
4. Tasks ko project board mein organize kiya.

**Explanation:**
- Milestone project ke goals aur progress track karta hai.
- GitHub Project tasks ko organize aur manage karta hai.

---

# Task 14: Create GitHub Actions Workflow

**Git Bash Commands:**

```bash
mkdir -p .github/workflows
touch .github/workflows/main.yml
```

**VS Code Work:**

`.github/workflows/main.yml` file open karke workflow code add kiya.

**main.yml Code:**

```yaml
name: Basic Workflow

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Display Message
        run: echo "GitHub Actions is working!"
```

**Explanation:**
- `name` – Workflow ka naam define karta hai.
- `on` – Batata hai workflow kab run hoga.
- `push` – Code push hone par workflow run hota hai.
- `pull_request` – Pull Request event par workflow run hota hai.
- `jobs` – Workflow ke tasks define karta hai.
- `steps` – Job ke andar execute hone wale steps hote hain.

**Purpose:** GitHub Actions ke through workflow automate kiya.

---

# Task 15: Resolve Merge Conflict

**Step 1: Create Feature Branch**

```bash
git checkout -b feature-conflict
```

**Step 2: VS Code mein Feature Branch ka index.html edit kiya.**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Library Management System</title>
</head>
<body>
    <h1>Library Management System - Feature Branch</h1>
</body>
</html>
```

**Step 3: Feature Branch Changes Commit Kiye.**

```bash
git add index.html
git commit -m "Updated index from feature branch"
```

**Step 4: Main Branch par Switch Kiya.**

```bash
git checkout main
```

**Step 5: Main Branch mein Same File Edit Ki.**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Library Management System</title>
</head>
<body>
    <h1>Library Management System - Main Branch</h1>
</body>
</html>
```

**Step 6: Main Branch Changes Commit Kiye.**

```bash
git add index.html
git commit -m "Updated index from main branch"
```

**Step 7: Merge Kiya.**

```bash
git merge feature-conflict
```

**Explanation:** Same file ki same line par different changes hone ki wajah se merge conflict aaya.

**Step 8: VS Code mein Conflict Resolve Kiya.**

Conflict markers remove karke final code rakha:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Library Management System</title>
</head>
<body>
    <h1>Library Management System</h1>
</body>
</html>
```

**Step 9: Resolved Changes Commit aur Push Kiye.**

```bash
git add index.html
git commit -m "Resolved merge conflict"
git push origin main
```

**Explanation:** Conflict resolve karke final code main branch mein save aur GitHub par upload kiya.

---

# Task 16: Create Release v1.0.0

**GitHub Work:**

1. Repository open ki.
2. Releases section mein gaye.
3. Create a new release par click kiya.
4. Tag version `v1.0.0` enter kiya.
5. Release title aur description add ki.
6. Publish release par click kiya.

**Explanation:** Release project ke ek specific version ko officially publish karta hai.

---

# Quick Git Commands Revision

| Command | Use |
|---|---|
| `mkdir folder` | New folder create karna |
| `cd folder` | Folder ke andar jaana |
| `git clone URL` | Repository copy karna |
| `touch file.html` | New file create karna |
| `git status` | Changes check karna |
| `git add .` | All changes staging mein add karna |
| `git commit -m "message"` | Changes save karna |
| `git branch` | Branches check karna |
| `git checkout -b branch-name` | New branch create karna |
| `git checkout main` | Main branch par switch karna |
| `git merge branch-name` | Branch merge karna |
| `git push origin main` | Main branch GitHub par upload karna |
| `git pull` | Latest changes download karna |

# Important GitHub Terms

- **Repository:** Project store karne ki jagah.
- **Clone:** GitHub repository ki local copy banana.
- **Commit:** Changes ka saved record.
- **Branch:** Main project se alag development line.
- **Merge:** Ek branch ke changes doosri branch mein combine karna.
- **Push:** Local changes GitHub par upload karna.
- **Pull:** GitHub se latest changes lena.
- **Pull Request:** Changes review aur merge karne ki request.
- **Issue:** Bug ya task track karna.
- **Milestone:** Project goals aur progress track karna.
- **GitHub Actions:** Workflow automate karna.
- **Release:** Project ka version publish karna.

# Conclusion

In 16 tasks ke through GitHub repository creation, cloning, file creation, VS Code coding, branching, committing, merging, pushing, Pull Requests, Issues, Milestones, GitHub Projects, GitHub Actions, merge conflict resolution aur release creation practically perform kiya.