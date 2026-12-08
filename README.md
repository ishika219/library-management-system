esrdtfgyhjn
Library Management System - Version 1.0































---

# Library Management System – GitHub Practical

## Introduction

Is practical mein hum Git aur GitHub ka use karke Library Management System project manage karenge. Ismein repository create karna, files banana, branches create karna, changes commit karna, merge karna aur merge conflict resolve karna seekhenge.

## Task 1: Create GitHub Repository

1. Sabse pehle GitHub open karke login karna hai.
2. New Repository par click karna hai.
3. Repository name `library-management-system` rakhna hai.
4. Visibility Public select karni hai.
5. Create Repository par click karna hai.

**Purpose:** GitHub par project repository create karna.

## Task 2: Clone Repository and Create Files

Git Bash open karke ye commands run karni hain:

```bash
cd ~
```
Meaning: Home directory mein jaana.

```bash
git clone https://github.com/ishika219/library-management-system.git lms
```
Meaning: GitHub repository ko laptop mein download karna aur folder ka naam `lms` rakhna.

```bash
cd lms
```
Meaning: LMS project folder ke andar jaana.

```bash
touch index.html books.html members.html README.md
```
Meaning: Project ke liye HTML aur README files create karna.

## Task 3: Create .gitignore File

```bash
touch .gitignore
```

Meaning: `.gitignore` naam ki file create karna.

**Purpose:** Is file ka use unselected files ko Git tracking se ignore karne ke liye hota hai.

## Task 4: Add and Commit Initial Files

```bash
git add .
```
Meaning: Project ki saari files ko staging area mein add karna.

```bash
git commit -m "Initial project setup"
```
Meaning: Project ka first commit save karna.

## Task 5: Create Feature Branch

```bash
git checkout -b feature-books
```

Meaning: `feature-books` naam ki new branch create karke us branch par switch karna.

**Purpose:** Books feature par alag branch mein work karna.

## Task 6: Add Book Management Feature

1. VS Code open karna.
2. `books.html` file open karna.
3. Book details add karna.
4. File ko Ctrl + S se save karna.

Git Bash commands:

```bash
git add books.html
```
Meaning: Books file ko staging area mein add karna.

```bash
git commit -m "Added book management feature"
```
Meaning: Book feature ke changes save karna.

```bash
git push -u origin feature-books
```
Meaning: Feature branch ko GitHub par upload karna.

## Task 7: Create Member Feature Branch

```bash
git checkout main
```
Meaning: Main branch par wapas jaana.

```bash
git checkout -b feature-members
```
Meaning: Members feature ke liye new branch create karna.

## Task 8: Add Member Management Feature

1. VS Code mein `members.html` open karna.
2. Member details add karna.
3. Ctrl + S se file save karna.

Git Bash commands:

```bash
git add members.html
```
Meaning: Members file ko staging area mein add karna.

```bash
git commit -m "Added member management feature"
```
Meaning: Member feature ke changes save karna.

```bash
git push -u origin feature-members
```
Meaning: Members branch ko GitHub par upload karna.

## Task 9: Merge Feature Branches into Main

```bash
git checkout main
```
Meaning: Main branch par switch karna.

```bash
git merge feature-books
```
Meaning: Books branch ke changes ko main branch mein merge karna.

```bash
git merge feature-members
```
Meaning: Members branch ke changes ko main branch mein merge karna.

**Purpose:** Dono feature branches ke changes ko main branch mein combine karna.

## Task 10: Push Main Branch

```bash
git push origin main
```

Meaning: Main branch ke merged changes ko GitHub par upload karna.

## Task 11: Pull Request and Review

1. Git Bash mein main branch par latest changes lena.
2. New `feature-pr` branch create karna.
3. VS Code mein README.md update karna.
4. File save karna.

Commands:

```bash
git checkout main
git pull origin main
git checkout -b feature-pr
git add README.md
git commit -m "Updated project README"
git push -u origin feature-pr
```

**GitHub Work:**

1. GitHub repository open karna.
2. Pull Requests section mein jaana.
3. New Pull Request create karna.
4. Files Changed section mein changes review karna.
5. Merge Pull Request par click karna.

**Purpose:** Pull Request ka use code changes ko review karne aur main branch mein merge karne ke liye hota hai.

## Task 12: Create Issues and Add Labels

**GitHub Work:**

1. Repository ke Issues section mein jaana.
2. Add Book Search Feature naam ka issue create karna.
3. Add Member Validation naam ka second issue create karna.
4. Issues ko suitable labels assign karna.

Example labels:
- enhancement
- bug

**Purpose:** Issues ka use project ke tasks, bugs aur improvements ko track karne ke liye hota hai.

## Task 13: Create Milestone and GitHub Project

**Milestone Create Karna:**

1. GitHub repository mein Issues section open karna.
2. Milestones par click karna.
3. New Milestone create karna.
4. Title `Version 1.0.0` rakhna.
5. Project issues ko milestone ke saath assign karna.

**GitHub Project Create Karna:**

1. Projects section open karna.
2. New Project par click karna.
3. Project name `Library Management Project` rakhna.
4. Board layout select karna.
5. Issues ko project board mein add karna.

**Purpose:** Milestone aur Project ka use project progress aur tasks ko organize karne ke liye hota hai.

## Task 14: GitHub Actions Workflow

Git Bash commands:

```bash
git checkout main
git pull origin main
mkdir -p .github/workflows
touch .github/workflows/main.yml
```

Meaning:

- `mkdir -p` se required folders create karna.
- `touch` se main.yml workflow file create karna.

VS Code mein `.github/workflows/main.yml` open karke ye code paste karna:

```yaml
name: Library Management System Check

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  check-files:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Check project files
        run: |
          test -f index.html
          test -f books.html
          test -f members.html
          test -f README.md
          echo "All required files are present."
```

File save karne ke baad commands run karna:

```bash
git add .github/workflows/main.yml
git commit -m "Added GitHub Actions workflow"
git push origin main
```

**Purpose:** GitHub Actions automatically workflow run karta hai jab code push hota hai ya Pull Request create hoti hai.

## Task 15: Resolve Merge Conflict

**Step 1: Feature Branch Create Karna**

```bash
git pull origin main
git checkout -b feature-conflict
```

Meaning: Latest code lena aur merge conflict demonstrate karne ke liye new branch create karna.

**Step 2: Feature Branch Mein Changes Karna**

VS Code mein `index.html` open karke content change karna aur save karna.

```bash
git add index.html
git commit -m "Updated heading in feature branch"
```

**Step 3: Main Branch Mein Different Changes Karna**

```bash
git checkout main
```

Ab same `index.html` file mein different content add karke save karna.

```bash
git add index.html
git commit -m "updated heading in main branch"
```

**Step 4: Merge Conflict Create Karna**

```bash
git merge feature-conflict
```

Meaning: Feature branch ko main mein merge karna. Same file ke same part mein different changes hone par merge conflict aa sakta hai.

**Step 5: Conflict Resolve Karna**

1. VS Code mein `index.html` open karna.
2. Conflict markers remove karna.
3. Final required content rakhna.
4. Ctrl + S se save karna.

**Step 6: Resolved Changes Commit Karna**

```bash
git add index.html
git commit -m "Resolved merge conflict"
git push origin main
```

Meaning: Resolved file ko stage karna, commit karna aur GitHub par push karna.

## Task 16: Create Release v1.0.0

Git Bash commands:

```bash
git tag -a v1.0.0 -m "lms version 1.0.0"
```

Meaning: Project ka version tag create karna.

```bash
git push origin v1.0.0
```

Meaning: Version tag ko GitHub par upload karna.

**GitHub Work:**

1. GitHub repository open karna.
2. Releases section mein jaana.
3. Create a new release par click karna.
4. Tag `v1.0.0` select karna.
5. Release title `Library Management System v1.0.0` likhna.
6. Description add karna.
7. Publish Release par click karna.

**Purpose:** Release ka use project ka stable version publish karne ke liye hota hai.

---

# Important Git Commands – Quick Revision

| Command | Meaning |
|---|---|
| `pwd` | Current folder ka path check karna |
| `ls` | Folder ki files dekhna |
| `cd` | Directory change karna |
| `git clone` | Repository download karna |
| `git status` | Files ki current status check karna |
| `git add .` | Saari files stage karna |
| `git commit` | Changes save karna |
| `git branch` | Branches dekhna |
| `git checkout` | Branch switch karna |
| `git checkout -b` | New branch create aur switch karna |
| `git merge` | Branch merge karna |
| `git push` | Changes GitHub par upload karna |
| `git pull` | GitHub se latest changes lena |
| `git log` | Commit history dekhna |
| `git tag` | Version tag create karna |

# Important GitHub Terms

**Repository:** Project ka online storage jahan files aur code store hote hain.

**Clone:** GitHub repository ki local copy laptop mein download karna.

**Commit:** Changes ka saved record create karna.

**Branch:** Main code se alag development line create karna.

**Merge:** Ek branch ke changes ko doosri branch mein combine karna.

**Merge Conflict:** Jab Git changes ko automatically combine nahi kar pata.

**Pull Request:** Code changes ko review aur merge karne ka process.

**Issue:** Project ke bugs aur tasks ko track karne ka method.

**Milestone:** Project ke goals aur progress ko track karna.

**GitHub Actions:** Workflow ko automatically execute karna.

**Release:** Project ka stable version publish karna.

# Conclusion

Is practical mein humne GitHub repository create karna, clone karna, files manage karna, branches create karna, commits karna, branches merge karna, Pull Request create karna, Issues aur Milestones manage karna, GitHub Actions use karna, merge conflict resolve karna aur final release publish karna seekha.





























