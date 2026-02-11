# React Calculator

A clean and responsive calculator web application built with **React** and **Vite**. It supports basic arithmetic operations with a real-time result preview, wrapped in a modern and intuitive user interface.

## Features

- Addition, subtraction, multiplication, and division
- Decimal point support
- Real-time result preview as you type
- Delete last character (DEL)
- Input validation to prevent invalid operator sequences
- Fully responsive design

## Tech Stack

| Technology                     | Purpose                                               |
| ------------------------------ | ----------------------------------------------------- |
| [React 19](https://react.dev/) | UI library for building the component-based interface |
| [Vite 7](https://vite.dev/)    | Fast build tool with Hot Module Replacement (HMR)     |
| [ESLint](https://eslint.org/)  | Code linting and quality enforcement                  |
| CSS3 (Custom Properties)       | Styling with CSS variables for a consistent theme     |

## Project Structure

```
my-react-app/
├── public/
│   └── vite.svg              # Favicon
├── src/
│   ├── assets/
│   │   └── react.svg          # React logo asset
│   ├── App.jsx                # Main calculator component (logic + UI)
│   ├── index.css              # Global styles and theme variables
│   └── main.jsx               # Application entry point
├── index.html                 # HTML template
├── vite.config.js             # Vite configuration
├── eslint.config.js           # ESLint configuration
├── package.json               # Dependencies and scripts
└── README.md
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm (comes with Node.js)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd my-react-app

# Install dependencies
npm install
```

### Running the App

```bash
# Start the development server
npm run dev
```

The app will be available at `http://localhost:5173`.

### Building for Production

```bash
# Create an optimized production build
npm run build

# Preview the production build locally
npm run preview
```

### Linting

```bash
npm run lint
```

## How It Works

The application is built around a single `App` component that manages two pieces of state:

- **`calc`** -- the current expression string displayed on screen
- **`result`** -- a live-evaluated preview of the expression

Key functions:

| Function            | Description                                                         |
| ------------------- | ------------------------------------------------------------------- |
| `updateCalc(value)` | Appends a digit or operator to the expression with input validation |
| `createDigits()`    | Dynamically generates digit buttons (1-9)                           |
| `calculate()`       | Evaluates the full expression and updates the display               |
| `deleteLast()`      | Removes the last character from the current expression              |
