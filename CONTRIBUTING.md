# Contributing to Course Grade Calculator

Thank you for your interest in contributing to **Course Grade Calculator**! Contributions of all kinds — bug fixes, UI improvements, new university grading systems, accessibility enhancements, and documentation updates — are welcome.

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

---

## Ways to Contribute

- **Report a Bug:** Found something broken? Open a [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) with clear reproduction steps.
- **Suggest a Feature:** Have an idea to improve the calculator or CGPA tracker? Open a [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md).
- **Request or Add a Grading System:** Help expand university support by opening a [Grading System Request](.github/ISSUE_TEMPLATE/grading_system_request.md) or adding one directly in `react-app/src/data/gradingSystems.js`.
- **Submit a Pull Request:** Fix an open issue, refine UI/UX, or improve documentation.

---

## Getting Started Locally

### Prerequisites

- **Node.js** (v18+ recommended)
- **npm** (bundled with Node.js)
- **Git**

### Setup

1. **Fork** the repository on GitHub and clone your fork:
   ```bash
   git clone https://github.com/<your-username>/Course-Grade-Calculator.git
   cd Course-Grade-Calculator
   ```

2. **Install dependencies** for the root workspace and the React app:
   ```bash
   npm install
   npm install --prefix react-app
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```
   The app will start locally via Vite (typically at `http://localhost:5173`).

---

## Development Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server for `react-app` |
| `npm run build` | Build the production bundle in `react-app/dist` |
| `npm run lint --prefix react-app` | Run ESLint across the React application |
| `npm run preview --prefix react-app` | Preview the production build locally |

---

## Pull Request Process

1. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
   Use descriptive branch prefixes such as `feat/`, `fix/`, `docs/`, or `refactor/`.

2. **Make your changes** cleanly and keep commits focused.
   - Follow existing React 19, Vite, and ESLint conventions in `react-app/`.
   - Ensure layouts remain responsive across both desktop and mobile viewports.
   - Never commit private credentials, API keys, or local `.env` secrets.

3. **Verify before pushing:**
   ```bash
   npm run lint --prefix react-app
   npm run build
   ```

4. **Push your branch and open a Pull Request** using the provided [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md).
   - Link any related issues (e.g., `Closes #12`).
   - Include before/after screenshots or recordings for visual or UI changes.

---

## Questions or Support

If you have questions about an issue or want to discuss a larger change before writing code, feel free to open an issue on [GitHub Issues](https://github.com/mubin25s/Course-Grade-Calculator/issues).
