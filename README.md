# Portfolio

This is the personal portfolio website of Pechetti Sai Vijay. It shows my skills, work experience, projects and contact details. It is built with React, Vite, Tailwind CSS and Framer Motion.

**Live website:** https://sai-vijay-portfolio.vercel.app

## 1. What you need

| Software | Version | Download |
| -------- | ------- | -------- |
| Node.js (includes npm) | 22.12 or newer (20.19 or newer in version 20 also works) | https://nodejs.org |
| Git | Any recent version | https://git-scm.com/downloads |

## 2. Download the project and install the packages

Open a terminal and run:

```bash
git clone https://github.com/vijaysai24/Portfolio.git
cd Portfolio
npm install
```

Run all the other commands on this page in the `Portfolio` folder too.

The newest design is on the `Dev_1.0.1` branch. To use it, run:

```bash
git checkout Dev_1.0.1
npm install
```

## 3. Settings and database

**You can skip this step.** This project has no backend, no database and no `.env` file.

The contact form opens the visitor's email app with the message ready to send.

## 4. Start the website

```bash
npm run dev
```

Open **http://localhost:5173** in your browser.

Keep this terminal open. To stop the website, press `Ctrl + C`.

## 5. Create the final version

```bash
npm run build
npm run preview
```

The first command creates the final website in the `dist` folder. The second command shows it at http://localhost:4173.

## Where to change things

| What | File |
| ---- | ---- |
| Name and introduction | `src/components/HeroSection.jsx` |
| About | `src/components/About.jsx` |
| Skills | `src/components/Skills.jsx` |
| Work experience | `src/components/Experience.jsx` |
| Projects | `src/components/ProjectList.jsx` |
| Contact details | `src/components/Contact.jsx` |
| Resume | Replace `public/resume.pdf` and keep the same file name |
| Page title | `index.html` |

On the `Dev_1.0.1` branch, most of the text is in one file: `src/data/portfolio.js`.

## All commands

| Command | What it does |
| ------- | ------------ |
| `npm install` | Installs the packages |
| `npm run dev` | Starts the website. The page updates when you change the code |
| `npm run build` | Creates the final version in the `dist` folder |
| `npm run preview` | Shows the final version on your computer (run `npm run build` first) |
| `npm run lint` | Checks the code for mistakes |

## Troubleshooting

| Problem | Solution |
| ------- | -------- |
| `node` or `npm` is not recognized | Install Node.js, then close the terminal and open a new one. |
| Windows PowerShell says "running scripts is disabled on this system" | Use Command Prompt instead, or type `npm.cmd` in place of `npm`. |
| `'vite' is not recognized` or `vite: not found` | Run `npm install` in the `Portfolio` folder. |
| `Could not read package.json` | You are in the wrong folder. Go to the `Portfolio` folder. |
| `Failed to resolve import ...` | Run `npm install` again. This can happen after you change the branch. |
| The page does not open on port 5173 | Look at the terminal. If 5173 is busy, Vite uses another port and shows the address there. |
| The contact form does nothing | Set a default email app on your computer. |
