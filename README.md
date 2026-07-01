# 🌗 Theme Changer — React Context API Project

A clean and minimal React application that demonstrates **light/dark theme switching** using the **React Context API**. Built as a hands-on learning project while exploring global state management in React.

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

---

## ✨ Features

- 🌙 **Dark / Light mode toggle** — seamlessly switches the entire app theme
- ⚛️ **React Context API** — global theme state shared across components without prop drilling
- 🎨 **Tailwind CSS dark mode** — uses `dark:` variant classes for instant theme-aware styling
- 🔄 **`useEffect` sync** — keeps the `<html>` class in sync with the current theme state
- 🧩 **Reusable custom hook** — `useTheme()` hook for clean context consumption

---

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| React | ^19.2.6 | UI Library |
| Vite | ^8.0.12 | Build Tool & Dev Server |
| Tailwind CSS | ^4.3.1 | Utility-first CSS Styling |
| React Router DOM | ^7.18.0 | Client-side Routing |
| ESLint | ^10.3.0 | Code Linting |

---

## 📁 Project Structure

```
src/
├── contexts/
│   └── Theme.js          # ThemeContext, ThemeProvider & useTheme custom hook
├── components/
│   ├── ThemeButton.jsx   # Toggle switch UI component
│   └── Card.jsx          # Product card (theme-aware)
├── App.jsx               # Root component — state + context wiring
├── App.css               # App-level styles
├── index.css             # Global styles
└── main.jsx              # React DOM entry point
```

---

## ⚙️ How It Works

### 1. Context Setup (`contexts/Theme.js`)
A `ThemeContext` is created with a default value. The `ThemeProvider` is exported directly from the context, and a custom `useTheme()` hook wraps `useContext` for clean consumption anywhere in the tree.

```js
export const ThemeContext = createContext({ themeMode: "light", ... });
export const ThemeProvider = ThemeContext.Provider;
export default function useTheme() {
  return useContext(ThemeContext);
}
```

### 2. State Management (`App.jsx`)
`themeMode` state lives in `App`. Two updater functions (`lightTheme` / `darkTheme`) are passed through the `ThemeProvider`. A `useEffect` applies the theme class directly to the `<html>` element, enabling Tailwind's `dark:` variants globally.

```jsx
useEffect(() => {
  document.querySelector('html').classList.remove("dark", "light");
  document.querySelector('html').classList.add(themeMode);
}, [themeMode]);
```

### 3. Toggle Component (`ThemeButton.jsx`)
Reads `themeMode`, `darkTheme`, and `lightTheme` from context via `useTheme()`. Renders a styled checkbox toggle that fires the appropriate context function on change.

### 4. Theme-Aware Card (`Card.jsx`)
Uses Tailwind's `dark:` variant classes (e.g., `dark:bg-gray-800`, `dark:text-white`) to automatically adapt its appearance based on the active theme class on `<html>`.

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher)
- npm

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-username/theme-changer.git
cd theme-changer

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start local dev server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint checks |

---

## 🧠 Key Concepts Practiced

- ✅ **`createContext`** — creating a context with a default value
- ✅ **`useContext`** — consuming context inside functional components
- ✅ **Custom Hooks** — abstracting context logic into `useTheme()`
- ✅ **`useEffect`** — syncing React state with DOM side effects
- ✅ **Tailwind CSS `dark:` mode** — class-based dark mode strategy

---

## 📸 Preview

| Light Mode | Dark Mode |
|---|---|
| White card background, light UI | Dark gray card, white text |

> Toggle the switch in the top-right corner to switch themes!

---

## 📚 Learning Reference

This project was built as part of a React learning journey, specifically exploring:
- [React Context API Docs](https://react.dev/reference/react/createContext)
- [Tailwind CSS Dark Mode](https://tailwindcss.com/docs/dark-mode)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
