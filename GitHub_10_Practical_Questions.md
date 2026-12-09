:::writing{variant="document" id="73192"}
# GitHub Practical – 10 Important Questions with Solutions

## Question 1: College Website Using Git and GitHub

**Aim:** Create a GitHub repository for a college website. Clone it, create feature branches, modify files, commit changes, merge branches, resolve a conflict, and push the final code to GitHub.

### Step 1: Create Repository and Clone

GitHub par `college-website` naam ka public repository create karo.

```bash
git clone https://github.com/USERNAME/college-website.git
cd college-website
```

### Step 2: Create Website Files

```bash
touch index.html about.html courses.html contact.html README.md
```

### Step 3: Add Initial Code

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>College Website</title>
</head>
<body>
    <h1>Welcome to Our College</h1>
    <p>Welcome to the official college website.</p>
</body>
</html>
```

**about.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>About College</title>
</head>
<body>
    <h1>About Our College</h1>
    <p>Our college provides quality education.</p>
</body>
</html>
```

**courses.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Courses</title>
</head>
<body>
    <h1>Available Courses</h1>
    <ul>
        <li>BCA</li>
        <li>BBA</li>
        <li>MCA</li>
    </ul>
</body>
</html>
```

### Step 4: Initial Commit

```bash
git add .
git commit -m "Initial college website setup"
git push -u origin main
```

### Step 5: Create Feature Branches

```bash
git checkout -b feature-about
```

About page edit karne ke baad:

```bash
git add about.html
git commit -m "Added about page"
git push -u origin feature-about
```

Courses branch:

```bash
git checkout main
git checkout -b feature-courses
```

Courses page edit karne ke baad:

```bash
git add courses.html
git commit -m "Added courses page"
git push -u origin feature-courses
```

### Step 6: Merge Branches

```bash
git checkout main
git merge feature-about
git merge feature-courses
git push origin main
```

### Step 7: Resolve Merge Conflict

Feature branch mein index.html ki heading change karo:

```html
<h1>College Website - Feature Branch</h1>
```

Main branch mein same heading change karo:

```html
<h1>College Website - Main Branch</h1>
```

Ab merge karo:

```bash
git checkout main
git merge feature-conflict
```

Conflict ko VS Code mein resolve karke final heading rakho:

```html
<h1>College Website</h1>
```

```bash
git add index.html
git commit -m "Resolved merge conflict"
git push origin main
```

**Result:** College website repository create ki, branches merge ki, conflict resolve kiya aur final code GitHub par push kiya.

---

## Question 2: Student Management Application Using Git and GitHub

**Aim:** Develop a student management application using Git and GitHub. Configure .gitignore, create README, maintain commit history, create feature branches, merge changes and publish the project.

### Step 1: Create and Clone Repository

GitHub repository name: `student-management-system`

```bash
git clone https://github.com/USERNAME/student-management-system.git
cd student-management-system
```

### Step 2: Create Files

```bash
touch index.html students.html README.md .gitignore
```

### Step 3: Configure .gitignore

```gitignore
node_modules/
.env
*.log
.DS_Store
```

**Explanation:** Unnecessary files ko Git tracking se ignore karta hai.

### Step 4: Create README.md

```markdown
# Student Management System

This project manages student information.

## Features
- Add Students
- View Students
- Manage Student Records
```

### Step 5: Create index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Student Management System</title>
</head>
<body>
    <h1>Student Management System</h1>
    <p>Manage student records easily.</p>
</body>
</html>
```

### Step 6: Initial Commit

```bash
git add .
git commit -m "Initial student management setup"
git push -u origin main
```

### Step 7: Create Feature Branch

```bash
git checkout -b feature-students
```

**students.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Student Records</title>
</head>
<body>
    <h1>Student Records</h1>
    <ul>
        <li>Student 1</li>
        <li>Student 2</li>
        <li>Student 3</li>
    </ul>
</body>
</html>
```

### Step 8: Commit and Push

```bash
git add students.html
git commit -m "Added student records feature"
git push -u origin feature-students
```

### Step 9: Merge Changes

```bash
git checkout main
git merge feature-students
git push origin main
```

### Step 10: Check Commit History

```bash
git log --oneline
```

**Explanation:** Project ke previous commits aur unki history display hoti hai.

**Result:** Student Management System develop kiya, .gitignore aur README configure ki, commits maintain kiye aur feature branch merge karke GitHub par publish kiya.

---

## Question 3: Library Management System with Pull Requests and Release

**Aim:** Create a library management repository, develop features on separate branches, collaborate using pull requests, resolve conflicts and publish a release.

### Step 1: Create and Clone Repository

Repository name: `library-management-system`

```bash
git clone https://github.com/USERNAME/library-management-system.git
cd library-management-system
```

### Step 2: Create Files

```bash
touch index.html books.html members.html README.md
```

### Step 3: Main Homepage Code

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Library Management System</title>
</head>
<body>
    <h1>Library Management System</h1>
    <p>Manage library books and members.</p>
</body>
</html>
```

### Step 4: Initial Commit

```bash
git add .
git commit -m "Initial library project setup"
git push -u origin main
```

### Step 5: Develop Book Feature

```bash
git checkout -b feature-books
```

**books.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Books</title>
</head>
<body>
    <h1>Available Books</h1>
    <ul>
        <li>HTML Basics</li>
        <li>CSS Fundamentals</li>
        <li>JavaScript</li>
    </ul>
</body>
</html>
```

```bash
git add books.html
git commit -m "Added books feature"
git push -u origin feature-books
```

### Step 6: Develop Members Feature

```bash
git checkout main
git checkout -b feature-members
```

**members.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Library Members</title>
</head>
<body>
    <h1>Library Members</h1>
    <p>Member records are maintained here.</p>
</body>
</html>
```

```bash
git add members.html
git commit -m "Added members feature"
git push -u origin feature-members
```

### Step 7: Create Pull Requests

GitHub website par:

1. Pull requests tab open karo.
2. New pull request click karo.
3. Base branch `main` select karo.
4. Compare branch `feature-books` select karo.
5. Create pull request click karo.
6. Review karke merge karo.
7. Same process `feature-members` ke liye repeat karo.

**Collaboration:** Collaborator ko repository Settings → Collaborators section se invite kar sakte hain. Invite accept karne ke baad woh contributions kar sakta hai.

### Step 8: Resolve Merge Conflict

Same file ki same line par main aur feature branch mein different changes karo. Merge karte waqt conflict aane par VS Code mein correct final content select karo.

```bash
git add index.html
git commit -m "Resolved library merge conflict"
git push origin main
```

### Step 9: Publish Release

GitHub website par:

1. Releases section open karo.
2. Create a new release click karo.
3. Tag: `v1.0.0`
4. Release title: `Library Management System v1.0.0`
5. Description: `Initial release with book and member management features.`
6. Publish release click karo.

**Result:** Library project mein feature branches, Pull Requests, conflict resolution aur versioned release successfully demonstrate kiya.

---

## Question 4: Online Examination System Using Issues, Labels, Milestones and Projects

**Aim:** Create an online examination repository and track tasks using Issues, Labels, Collaborators, Milestones and GitHub Projects.

### Step 1: Create Repository

Repository name: `online-examination-system`

```bash
git clone https://github.com/USERNAME/online-examination-system.git
cd online-examination-system
```

### Step 2: Create Files

```bash
touch index.html exam.html README.md
```

### Step 3: Create Homepage

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Online Examination System</title>
</head>
<body>
    <h1>Online Examination System</h1>
    <p>Welcome to online examinations.</p>
</body>
</html>
```

### Step 4: Create Exam Page

**exam.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Online Exam</title>
</head>
<body>
    <h1>Online Examination</h1>
    <p>Answer the examination questions.</p>
    <button>Submit Exam</button>
</body>
</html>
```

### Step 5: Commit and Push

```bash
git add .
git commit -m "Initial examination system setup"
git push -u origin main
```

### Step 6: Create Issues

GitHub → Issues → New Issue.

Example issues:
- Create Student Login
- Add Examination Page
- Add Question Management
- Add Result Generation

### Step 7: Apply Labels

Issues par suitable labels apply karo:

- `bug` – Error ya problem.
- `enhancement` – New feature.
- `documentation` – Documentation work.
- `help wanted` – Assistance required.

### Step 8: Assign Collaborators

Repository → Settings → Collaborators → Add people.

Collaborator ko invite bhejo. Accept karne ke baad woh assigned work kar sakta hai.

### Step 9: Create Milestone

Issues → Milestones → New Milestone.

Example:
- Title: `Version 1.0`
- Description: `Complete basic examination system features.`

Related issues ko milestone assign karo.

### Step 10: Create GitHub Project

Repository → Projects → New Project.

Project board mein columns create karo:
- Todo
- In Progress
- Done

Issues ko board par add karke progress manage karo.

**Result:** Online Examination System ke tasks Issues, Labels, Collaborators, Milestones aur GitHub Projects ke through manage kiye.

---

## Question 5: College Admission Website with GitHub Actions and Release

**Aim:** Develop a college admission website, create and merge branches, review Pull Requests, configure GitHub Actions and publish a release.

### Step 1: Create and Clone Repository

Repository name: `college-admission-website`

```bash
git clone https://github.com/USERNAME/college-admission-website.git
cd college-admission-website
```

### Step 2: Create Files

```bash
touch index.html admission.html README.md
```

### Step 3: Create Homepage

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>College Admission</title>
</head>
<body>
    <h1>Welcome to College Admission Portal</h1>
    <p>Apply for admission online.</p>
</body>
</html>
```

### Step 4: Create Admission Page

**admission.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Admission Form</title>
</head>
<body>
    <h1>Admission Form</h1>
    <form>
        <label>Student Name:</label>
        <input type="text"><br><br>
        <label>Email:</label>
        <input type="email"><br><br>
        <button type="submit">Apply</button>
    </form>
</body>
</html>
```

### Step 5: Initial Commit

```bash
git add .
git commit -m "Initial admission website setup"
git push -u origin main
```

### Step 6: Create Feature Branch

```bash
git checkout -b feature-admission
```

Admission page changes save karo:

```bash
git add admission.html
git commit -m "Added admission form"
git push -u origin feature-admission
```

### Step 7: Review Pull Request

GitHub → Pull requests → New pull request.

- Base: `main`
- Compare: `feature-admission`

Create, review aur merge karo.

### Step 8: Configure GitHub Actions

```bash
mkdir -p .github/workflows
touch .github/workflows/main.yml
```

**.github/workflows/main.yml**

```yaml
name: College Admission Workflow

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
        run: echo "Admission Website Workflow Running"
```

### Step 9: Commit and Push Workflow

```bash
git add .github/workflows/main.yml
git commit -m "Added GitHub Actions workflow"
git push origin main
```

### Step 10: Publish Release

GitHub → Releases → Create a new release.

- Tag: `v1.0.0`
- Title: `College Admission Website v1.0.0`
- Release Notes: `Initial release with admission form and automated workflow.`

Publish release karo.

**Result:** College Admission Website develop ki, Pull Request review ki, GitHub Actions configure ki aur release publish kiya.

---

## Question 6: Inventory Management System

**Aim:** Demonstrate staging, commits, branching, merging, conflict resolution, remote synchronization, issue tracking and release management.

### Step 1: Create and Clone Repository

Repository name: `inventory-management-system`

```bash
git clone https://github.com/USERNAME/inventory-management-system.git
cd inventory-management-system
```

### Step 2: Create Files

```bash
touch index.html inventory.html README.md
```

### Step 3: Create Homepage

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Inventory Management</title>
</head>
<body>
    <h1>Inventory Management System</h1>
    <p>Manage your stock and products.</p>
</body>
</html>
```

### Step 4: Create Inventory Page

**inventory.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Inventory</title>
</head>
<body>
    <h1>Available Products</h1>
    <ul>
        <li>Laptop</li>
        <li>Keyboard</li>
        <li>Mouse</li>
    </ul>
</body>
</html>
```

### Step 5: Stage and Commit

```bash
git add .
git commit -m "Initial inventory setup"
```

**Explanation:** `git add` files staging mein add karta hai aur `git commit` changes ka record save karta hai.

### Step 6: Create Branch

```bash
git checkout -b feature-inventory
```

Changes ke baad:

```bash
git add inventory.html
git commit -m "Added inventory feature"
git push -u origin feature-inventory
```

### Step 7: Merge Branch

```bash
git checkout main
git merge feature-inventory
git push origin main
```

### Step 8: Resolve Conflict

Main aur feature branch mein same file ki same line par different content add karo. Merge conflict ko VS Code mein resolve karo.

```bash
git add index.html
git commit -m "Resolved inventory conflict"
git push origin main
```

### Step 9: Remote Synchronization

```bash
git pull origin main
git push origin main
```

**Explanation:**
- `git pull` – Remote repository ke latest changes local system mein laata hai.
- `git push` – Local changes remote repository par upload karta hai.

### Step 10: Issue Tracking

GitHub → Issues → New Issue.

Example: `Add New Product Feature`.

Suitable label apply karo.

### Step 11: Publish Release

GitHub → Releases → Create a new release.

- Tag: `v1.0.0`
- Title: `Inventory Management v1.0.0`
- Description: `Initial inventory management release.`

**Result:** Inventory project mein Git operations, issue tracking aur release management perform kiya.

---

## Question 7: Collaborative Portfolio Website

**Aim:** Develop a portfolio collaboratively using feature branches, commits, pushes, Pull Requests, Issues, Labels, Milestones and GitHub Projects.

### Step 1: Create Shared Repository

Repository name: `portfolio-website`

```bash
git clone https://github.com/USERNAME/portfolio-website.git
cd portfolio-website
```

Collaborator ko GitHub Settings → Collaborators se invite karo.

### Step 2: Create Files

```bash
touch index.html about.html skills.html contact.html README.md
```

### Step 3: Create Main Homepage

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Portfolio</title>
</head>
<body>
    <h1>Welcome to My Portfolio</h1>
    <p>My personal portfolio website.</p>
</body>
</html>
```

### Step 4: Create About Page Branch

```bash
git checkout -b feature-about
```

**about.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>About Me</title>
</head>
<body>
    <h1>About Me</h1>
    <p>I am a student interested in technology.</p>
</body>
</html>
```

```bash
git add about.html
git commit -m "Added about page"
git push -u origin feature-about
```

### Step 5: Create Skills Branch

```bash
git checkout main
git checkout -b feature-skills
```

**skills.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Skills</title>
</head>
<body>
    <h1>My Skills</h1>
    <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
    </ul>
</body>
</html>
```

```bash
git add skills.html
git commit -m "Added skills page"
git push -u origin feature-skills
```

### Step 6: Create Pull Requests

GitHub par `feature-about` aur `feature-skills` ke liye separate Pull Requests create karo.

Collaborator changes review karega aur approve karke merge karega.

### Step 7: Create Issues and Labels

Example issues:
- Design Homepage
- Add About Page
- Add Skills Section
- Create Contact Page

Labels:
- `enhancement`
- `bug`
- `documentation`

### Step 8: Create Milestone

Milestone title: `Portfolio Version 1.0`

Related issues ko milestone assign karo.

### Step 9: Create GitHub Project

Project board create karo with columns:
- Todo
- In Progress
- Done

Issues ko board mein add karke progress track karo.

### Step 10: Push Final Changes

```bash
git checkout main
git pull origin main
git push origin main
```

**Result:** Portfolio website collaboratively develop ki aur GitHub collaboration features use kiye.

---

## Question 8: Employee Management System

**Aim:** Maintain documentation, configure .gitignore, manage branches and commits, resolve conflict, configure GitHub Actions and publish a versioned release.

### Step 1: Create and Clone Repository

Repository name: `employee-management-system`

```bash
git clone https://github.com/USERNAME/employee-management-system.git
cd employee-management-system
```

### Step 2: Create Files

```bash
touch index.html employees.html README.md .gitignore
```

### Step 3: Configure .gitignore

```gitignore
node_modules/
.env
*.log
.DS_Store
```

### Step 4: Create README

```markdown
# Employee Management System

This project manages employee records.

## Features
- View Employees
- Manage Employee Information
```

### Step 5: Create Homepage

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Employee Management</title>
</head>
<body>
    <h1>Employee Management System</h1>
    <p>Manage employee records.</p>
</body>
</html>
```

### Step 6: Create Employee Page

**employees.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Employees</title>
</head>
<body>
    <h1>Employee Records</h1>
    <ul>
        <li>Employee 1</li>
        <li>Employee 2</li>
        <li>Employee 3</li>
    </ul>
</body>
</html>
```

### Step 7: Initial Commit

```bash
git add .
git commit -m "Initial employee management setup"
git push -u origin main
```

### Step 8: Create Feature Branch

```bash
git checkout -b feature-employees
```

Changes ke baad:

```bash
git add employees.html
git commit -m "Added employee feature"
git push -u origin feature-employees
```

### Step 9: Merge and Resolve Conflict

```bash
git checkout main
git merge feature-employees
```

Agar conflict aaye toh VS Code mein correct content select karke:

```bash
git add employees.html
git commit -m "Resolved employee merge conflict"
git push origin main
```

### Step 10: Configure GitHub Actions

```bash
mkdir -p .github/workflows
touch .github/workflows/main.yml
```

**main.yml**

```yaml
name: Employee Workflow

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Display Message
        run: echo "Employee System Workflow Running"
```

### Step 11: Publish Release

GitHub → Releases → Create a new release.

- Tag: `v1.0.0`
- Title: `Employee Management System v1.0.0`
- Description: `Initial release with employee records and workflow configuration.`

**Result:** Employee Management System mein documentation, .gitignore, branches, commits, conflict resolution, Actions aur release management perform kiya.

---

## Question 9: College Event Management Application

**Aim:** Develop a college event application and use GitHub collaboration, Pull Requests, Issues, Labels, Milestones, Projects, branches and releases.

### Step 1: Create and Clone Repository

Repository name: `college-event-management`

```bash
git clone https://github.com/USERNAME/college-event-management.git
cd college-event-management
```

### Step 2: Create Files

```bash
touch index.html events.html README.md
```

### Step 3: Create Homepage

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>College Event Management</title>
</head>
<body>
    <h1>College Event Management</h1>
    <p>Manage college events easily.</p>
</body>
</html>
```

### Step 4: Create Events Page

**events.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>College Events</title>
</head>
<body>
    <h1>Upcoming Events</h1>
    <ul>
        <li>Annual Function</li>
        <li>Sports Day</li>
        <li>Technical Fest</li>
    </ul>
</body>
</html>
```

### Step 5: Initial Commit

```bash
git add .
git commit -m "Initial event management setup"
git push -u origin main
```

### Step 6: Create Feature Branch

```bash
git checkout -b feature-events
```

Changes ke baad:

```bash
git add events.html
git commit -m "Added college events feature"
git push -u origin feature-events
```

### Step 7: Create Pull Request

GitHub → Pull Requests → New Pull Request.

- Base: `main`
- Compare: `feature-events`

Review karke merge karo.

### Step 8: Create Issues and Labels

Example issues:
- Add Event Details
- Add Registration Feature
- Update Event List

Labels:
- `enhancement`
- `bug`
- `documentation`

### Step 9: Create Milestone and Project

Milestone: `College Event Version 1.0`

GitHub Projects mein Todo, In Progress aur Done columns create karo. Issues ko project board mein add karo.

### Step 10: Publish Final Release

GitHub → Releases → Create a new release.

- Tag: `v1.0.0`
- Title: `College Event Management v1.0.0`
- Description: `Initial release with college event listing features.`

**Result:** College Event Management Application develop ki aur GitHub ke collaboration aur project management features use kiye.

---

## Question 10: Complete Hospital Management System on GitHub

**Aim:** Create and manage a complete hospital management repository including README, .gitignore, branches, commits, merging, conflicts, collaboration, Pull Requests, Issues, Labels, Milestones, Projects, Actions and releases.

### Step 1: Create and Clone Repository

Repository name: `hospital-management-system`

```bash
git clone https://github.com/USERNAME/hospital-management-system.git
cd hospital-management-system
```

### Step 2: Create Project Files

```bash
touch index.html patients.html doctors.html appointments.html README.md .gitignore
```

### Step 3: Create .gitignore

```gitignore
node_modules/
.env
*.log
.DS_Store
```

### Step 4: Create README

```markdown
# Hospital Management System

This project manages basic hospital information.

## Features
- Patient Records
- Doctor Records
- Appointments
```

### Step 5: Create Homepage

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Hospital Management System</title>
</head>
<body>
    <h1>Hospital Management System</h1>
    <p>Manage hospital information.</p>
</body>
</html>
```

### Step 6: Create Patient Page

**patients.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Patients</title>
</head>
<body>
    <h1>Patient Records</h1>
    <p>Manage patient information.</p>
</body>
</html>
```

### Step 7: Create Doctor Page

**doctors.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Doctors</title>
</head>
<body>
    <h1>Doctor Records</h1>
    <p>Manage doctor information.</p>
</body>
</html>
```

### Step 8: Create Appointment Page

**appointments.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Appointments</title>
</head>
<body>
    <h1>Hospital Appointments</h1>
    <p>Manage patient appointments.</p>
</body>
</html>
```

### Step 9: Initial Commit

```bash
git add .
git commit -m "Initial hospital management setup"
git push -u origin main
```

### Step 10: Create Feature Branches

Patient feature:

```bash
git checkout -b feature-patients
git add patients.html
git commit -m "Added patient feature"
git push -u origin feature-patients
```

Doctor feature:

```bash
git checkout main
git checkout -b feature-doctors
git add doctors.html
git commit -m "Added doctor feature"
git push -u origin feature-doctors
```

Appointment feature:

```bash
git checkout main
git checkout -b feature-appointments
git add appointments.html
git commit -m "Added appointment feature"
git push -u origin feature-appointments
```

### Step 11: Merge Branches

```bash
git checkout main
git merge feature-patients
git merge feature-doctors
git merge feature-appointments
git push origin main
```

### Step 12: Resolve Merge Conflict

Same file ki same line par main aur feature branch mein different changes karo.

```bash
git merge feature-conflict
```

VS Code mein conflict resolve karke final content save karo.

```bash
git add index.html
git commit -m "Resolved hospital merge conflict"
git push origin main
```

### Step 13: Collaboration and Pull Requests

GitHub Settings → Collaborators se collaborator invite karo.

Feature branch push karne ke baad Pull Request create karo, review karo aur merge karo.

### Step 14: Create Issues and Labels

Example issues:
- Add Patient Records
- Add Doctor Information
- Manage Appointments

Labels:
- `bug`
- `enhancement`
- `documentation`

### Step 15: Create Milestone

Milestone title: `Hospital Management Version 1.0`

Related issues ko milestone assign karo.

### Step 16: Create GitHub Project

Project board create karo with:
- Todo
- In Progress
- Done

Issues ko board mein add karke progress manage karo.

### Step 17: Configure GitHub Actions

```bash
mkdir -p .github/workflows
touch .github/workflows/main.yml
```

**main.yml**

```yaml
name: Hospital Management Workflow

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
        run: echo "Hospital Management Workflow Running"
```

Workflow ko commit aur push karo:

```bash
git add .github/workflows/main.yml
git commit -m "Added hospital GitHub Actions workflow"
git push origin main
```

### Step 18: Publish Versioned Release

GitHub → Releases → Create a new release.

- Tag: `v1.0.0`
- Title: `Hospital Management System v1.0.0`
- Release Notes: `Initial release including patient, doctor and appointment management features.`

Publish release par click karo.

**Result:** Hospital Management System ke complete development workflow ko GitHub par manage kiya, including documentation, branching, collaboration, conflict resolution, automation and release management.

---

# Quick Revision – Common Git Commands

| Command | Use |
|---|---|
| `mkdir folder` | New folder create karna |
| `cd folder` | Folder ke andar jaana |
| `git clone URL` | Repository clone karna |
| `touch file.html` | New file create karna |
| `git status` | Current changes check karna |
| `git add .` | All changes staging mein add karna |
| `git commit -m "message"` | Changes ka record save karna |
| `git log --oneline` | Commit history check karna |
| `git branch` | Branches check karna |
| `git checkout -b name` | New branch create karna |
| `git checkout main` | Main branch par switch karna |
| `git merge name` | Branch merge karna |
| `git pull origin main` | Remote changes local mein lana |
| `git push origin main` | Local changes GitHub par upload karna |

# Important GitHub Terms

- **Repository:** Project store karne ki jagah.
- **Clone:** Repository ki local copy banana.
- **Commit:** Changes ka saved record.
- **Branch:** Main project se alag development line.
- **Merge:** Branches ke changes combine karna.
- **Push:** Local changes GitHub par upload karna.
- **Pull:** GitHub se latest changes lena.
- **Pull Request:** Changes review aur merge karne ki request.
- **Collaborator:** Project mein contribution karne wala person.
- **Issue:** Bug ya task track karna.
- **Label:** Issues ko category dena.
- **Milestone:** Project goals aur progress track karna.
- **GitHub Projects:** Tasks ko board par organize karna.
- **GitHub Actions:** Workflow automate karna.
- **Release:** Project ka version publish karna.

# Conclusion

In 10 practical questions ke through different software projects create karna, Git commands use karna, VS Code mein HTML coding karna, GitHub par collaboration, Pull Requests, Issues, Labels, Milestones, Projects, GitHub Actions, merge conflict resolution aur versioned releases practically demonstrate kiye.
:::