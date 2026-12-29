# My Daily Tasks — To-do Application

A clean, responsive, single-page to-do application layout built with **HTML5 and CSS3**. This project was created as a front-end design and Git/GitHub assignment.

## Features

- Task form with task title, due date, priority selector, and Add Task button.
- All, Active, and Completed filter links.
- Five sample tasks with checkboxes, due dates, priority labels, and Edit/Delete buttons.
- Different colors for Low, Medium, and High priorities.
- Completed task titles display with a line through when their checkbox is selected.
- Responsive layout for desktop, tablet, and mobile screens.

> **Note:** This assignment version uses HTML and CSS only. The form, filter links, and Edit/Delete buttons are visual interface elements; adding, editing, deleting, saving, and filtering tasks dynamically would require JavaScript and is outside this HTML/CSS-only implementation.

## Project structure

```text
to-do-application/
├── index.html
├── css/
│   ├── style.css
│   └── responsive.css
└── README.md
```

## Run locally in VS Code

1. Download or clone this repository.
2. Open the `to-do-application` folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the **Live Server** extension in VS Code.
4. Resize the browser window to check the desktop and mobile layouts.

No package installation or build step is required.

## Responsive design

- Desktop: form fields are displayed in one row.
- Tablet: form fields use a two-column layout.
- Mobile (560px and below): form fields are stacked vertically and task cards adapt to the narrow screen.

## Git setup and required commit history

Open the VS Code terminal in the project folder and run these commands **in order**. The staged files are deliberately separated so the history shows the HTML, styling, and responsive-design milestones.

### 1. Initialize Git and commit the HTML structure

```bash
git init
git add index.html README.md
git commit -m "Add HTML structure for todo application"
```

### 2. Commit the desktop styling

```bash
git add css/style.css
git commit -m "Add CSS styling for todo application"
```

### 3. Commit the responsive design

```bash
git add css/responsive.css
git commit -m "Make todo application responsive"
```

The responsive rules are in a separate stylesheet so each assignment milestone can be committed cleanly and independently.

## Verify Git status and commit history

```bash
git status
git log --oneline
```

Take screenshots of the terminal output for your assignment evidence. After all changes are committed, `git status` should report a clean working tree.

## Publish to GitHub

1. Sign in to GitHub and create a **public** repository named `to-do-application`.
2. Do not initialize the GitHub repository with a README, license, or `.gitignore` because this project already contains a README.
3. In your VS Code terminal, replace `YOUR-GITHUB-USERNAME` with your GitHub username and run:

```bash
git branch -M main
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/to-do-application.git
git push -u origin main
```

If you already configured a remote named `origin`, check it with `git remote -v` instead of adding it again.

## Repository link

After publishing, add your actual repository URL to your assignment submission:

`https://github.com/YOUR-GITHUB-USERNAME/to-do-application`

## Screenshots to attach

- Desktop view of the application.
- Mobile view of the application (use browser developer tools/device emulation or a narrow browser window).
- `git status` output.
- `git log --oneline` output.
- Public GitHub repository page showing the project files.
