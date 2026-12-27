# Hamlet Information System — Frontend

React frontend for the Hamlet Information System (HIS), a community report
management app with hoax-checking support. It talks to the HIS backend API
(see the `HIS-Backend` repository) through `src/services/api.js`.

## Tech stack

From `package.json`:

- React 19 + React Router 7, bootstrapped with Create React App (`react-scripts` 5)
- Material UI 6 (`@mui/material`, `@mui/icons-material`, `@mui/x-date-pickers`) with Emotion
- Axios for API calls, `jwt-decode` for reading the auth token
- Chart.js with `react-chartjs-2` for dashboard charts
- Bootstrap 5, `react-icons`, `react-paginate`, `html2pdf.js`

## Pages

From `src/pages/`:

- `LandingPage`, `Login`, `Register` — public entry and authentication
- `Dashboard` — summary charts
- `Reports`, `CreateReport`, `EditReport`, `ReportDetail` — report list (admin and user tables), creation, editing, and detail
- `Archives` — archived reports with detail modal and delete dialog
- `UserManagement` — user list, create user, edit role, delete user
- `Profile` — view and edit profile
- `NotFound`, `Unauthorized` — fallback pages

Route guards live in `src/components/Routes/` (`PrivateRoute`,
`ProtectedRoute`); auth and theme state in `src/context/` (`AuthContext`,
`ThemeContext`); navigation in `src/components/Navbar/`.

## Run locally

```bash
npm install
npm start
```

The dev server runs on http://localhost:3000 and proxies API requests to
`http://localhost:3000` as configured by the `proxy` field in `package.json`;
adjust it to point at a running HIS backend.

## Scripts

- `npm start` — development server
- `npm run build` — production build into `build/`
- `npm test` — test runner (watch mode)
- `npm run lint` / `npm run lint:fix` — ESLint over `.js`/`.jsx` files
- `npm run format` — Prettier over `src/`

## Deployment files

The repository includes a `Dockerfile` and a `Jenkinsfile` for container and
CI builds.
