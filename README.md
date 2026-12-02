# learn-GitHub-Actions

A small learning project (started 20 April 2025) for practising GitHub Actions. It contains a minimal React + TypeScript + Vite app that is built by a CI workflow and can be packaged into a Docker image served by nginx.

## Features

- GitHub Actions workflow (`.github/workflows/build.yml`, "CI/CD Pipeline") that runs on pushes and pull requests to `main`: checks out the code, sets up Node.js 18, runs `npm install` and `npm run build`, then runs placeholder steps (`docker ps -a` and an `echo "Hello, World!"`).
- Multi-stage `Dockerfile`: builds the app with `node:18` and serves the `dist` output with `nginx:alpine` on port 80.
- A single-page React app that displays a heading.

## Tech Stack

- React 18, TypeScript, Vite 6
- ESLint
- GitHub Actions, Docker (nginx)

## Project Structure

```
.github/workflows/build.yml   CI workflow
Dockerfile                    Multi-stage build (node -> nginx)
src/                          React application (App.tsx, main.tsx)
index.html, vite.config.ts    Vite entry point and configuration
```

## Installation

```bash
git clone https://github.com/JeerasakAnanta/learn-GitHub-Actions.git
cd learn-GitHub-Actions
npm install
```

## Usage

```bash
npm run dev       # start the Vite dev server
npm run build     # type-check and build to dist/
npm run preview   # preview the production build
npm run lint      # run ESLint
```

Build and run with Docker:

```bash
docker build -t learn-github-actions .
docker run -p 8080:80 learn-github-actions
```

Then open http://localhost:8080.
