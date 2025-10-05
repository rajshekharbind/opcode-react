# 1. clone or copy the scaffold into a folder
git clone <your-repo-url> opcode-frontend
cd opcode-frontend

# 2. install dependencies
npm install

# 3. run dev server (Vite)
npm run dev


opcode-frontend/
├─ .gitignore
├─ package.json
├─ README.md
├─ index.html
├─ vite.config.js
├─ src/
│  ├─ main.jsx
│  ├─ App.jsx
│  ├─ styles.css
│  ├─ components/
│  │  └─ Header.jsx
│  └─ pages/
│     ├─ Home.jsx
│     └─ Opcode.jsx
└─ public/
   └─ favicon.ico

Git & GitHub quick commands
git init
git add .
git commit -m "Initial commit: OPCODE frontend scaffold"
git remote add origin git@github.com:yourusername/opcode-frontend.git
git branch -M main
git push -u origin main



