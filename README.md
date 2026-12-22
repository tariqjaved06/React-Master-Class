<div align="center">

# React Masterclass

A collection of React practice modules and small applications.

<sub>React · Vite · JavaScript</sub>

</div>

## At a glance

| Area | Details |
| --- | --- |
| Project example | Explore the [Recipe Finder](Recipe_Finder/Recipe_Finder/) and its search, filtering, and recipe components. |
| Get started | Run each project from its own folder beside its `package.json`. |

## 📖 About

This repository contains all the code, exercises, and projects for the **React Master Class**. Each module includes a starter folder (for you to code along) and a solution folder (to check your work).

By the end of the course you will be able to:

- Build modern, component-driven UIs with React
- Manage state effectively with Hooks, Context, and external libraries
- Fetch and cache server data with best practices
- Optimize performance and avoid common pitfalls
- Test, deploy, and maintain production React applications

---

## 🗂️ Course Curriculum

| Module | Topic | What You'll Learn |
|--------|-------|-------------------|
| 01 | **React Fundamentals** | JSX, components, props, rendering, lists & keys |
| 02 | **State & Events** | `useState`, event handling, controlled inputs, forms |
| 03 | **Hooks Deep Dive** | `useEffect`, `useRef`, `useMemo`, `useCallback`, custom hooks |
| 04 | **Advanced State Management** | `useReducer`, Context API, Redux Toolkit / Zustand |
| 05 | **Routing** | React Router, nested routes, protected routes, lazy loading |
| 06 | **Data Fetching** | Fetch/Axios, TanStack Query, caching, error & loading states |
| 07 | **Forms & Validation** | React Hook Form, Zod, accessible form patterns |
| 08 | **Styling** | CSS Modules, Tailwind CSS, styled-components |
| 09 | **Performance Optimization** | Memoization, code splitting, virtualization, profiling |
| 10 | **Testing** | Vitest, React Testing Library, mocking, E2E basics |
| 11 | **Advanced Patterns** | Compound components, render props, HOCs, error boundaries |
| 12 | **TypeScript with React** | Typing props, hooks, generics, context |
| 13 | **Capstone Project** | Full-featured app built from scratch |
| 14 | **Deployment** | Build, environment variables, CI/CD, Vercel/Netlify |

---

## 🧰 Prerequisites

Before starting, you should be comfortable with:

- HTML & CSS fundamentals
- JavaScript (ES6+): arrow functions, destructuring, modules, promises, `async/await`
- Basic command-line usage
- Git basics

**Required software:**

- [Node.js](https://nodejs.org/) v18 or higher
- [Git](https://git-scm.com/)
- A code editor (we recommend [VS Code](https://code.visualstudio.com/))

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/react-master-class.git
cd react-master-class
```

### 2. Pick a module

```bash
cd modules/01-react-fundamentals/starter
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 📁 Repository Structure

```
react-master-class/
├── modules/
│   ├── 01-react-fundamentals/
│   │   ├── starter/        # Code along here
│   │   ├── solution/       # Reference solution
│   │   └── notes.md        # Lesson notes & exercises
│   ├── 02-state-and-events/
│   ├── 03-hooks-deep-dive/
│   └── ...
├── projects/
│   └── capstone/           # Final project
├── resources/              # Cheat sheets, links, slides
├── .gitignore
├── LICENSE
└── README.md
```

---

## 📜 Available Scripts

Inside any module or project folder, you can run:

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Create an optimized production build |
| `npm run preview` | Preview the production build locally |
| `npm test` | Run the test suite |
| `npm run lint` | Lint the codebase with ESLint |
| `npm run format` | Format code with Prettier |

---

## 🛠️ Tech Stack

- **React 18+** — UI library
- **Vite** — Build tool and dev server
- **React Router** — Client-side routing
- **TanStack Query** — Server state management
- **Redux Toolkit / Zustand** — Global state management
- **React Hook Form + Zod** — Forms and validation
- **Tailwind CSS** — Styling
- **TypeScript** — Static typing
- **Vitest + React Testing Library** — Testing

---

## 🏆 Capstone Project

The final module guides you through building a complete application that includes:

- Authentication and protected routes
- CRUD operations with a REST API
- Optimistic updates and caching
- Responsive, accessible UI
- Unit and integration tests
- Deployment with CI/CD

---

## 💡 How to Get the Most Out of This Course

1. **Code along** — don't just watch; type the code yourself.
2. **Break things** — experiment and see what errors you get.
3. **Do the exercises** — each module ends with challenges.
4. **Compare with the solution** — only after you've tried it yourself.
5. **Build your own project** — apply what you learn to something you care about.

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/improve-module-03`
3. Commit your changes: `git commit -m "Improve explanation in module 03"`
4. Push to the branch: `git push origin feature/improve-module-03`
5. Open a Pull Request

Please open an issue first for major changes.

---

## ❓ Troubleshooting

**`npm install` fails**
Delete `node_modules` and `package-lock.json`, then run `npm install` again. Make sure you're on Node.js v18+.

**Port 5173 already in use**
Run `npm run dev -- --port 3000` to use a different port.

**Blank page after starting the app**
Check the browser console for errors and confirm you're in the right module folder.

---

## 📚 Additional Resources

- [Official React Docs](https://react.dev/)
- [React Router Docs](https://reactrouter.com/)
- [TanStack Query Docs](https://tanstack.com/query/latest)
- [Testing Library Docs](https://testing-library.com/docs/react-testing-library/intro/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/react.html)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 👤 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)
- Twitter/X: [@your-handle](https://twitter.com/your-handle)
- Website: [yourwebsite.com](https://yourwebsite.com)

---

⭐ If you found this course helpful, please give the repository a star!
