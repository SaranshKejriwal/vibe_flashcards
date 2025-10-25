# Vibe Flashcards

This project is an interactive flashcard application built with the latest version of Angular. It's designed to be a modern, performant, and visually appealing study tool.

## Getting Started

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Run the Development Server:**
   ```bash
   npm start
   ```
   Navigate to `http://localhost:4200/`. The app will automatically reload if you change any of the source files.

## Build

Run `npm run build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running Tests

Run `npm run test` to execute the unit tests via [Karma](https://karma-runner.github.io).

---

## File Structure & Purpose

Here is an overview of the important files and directories in this project:

- **`src/`**: This directory contains the core source code of the application.
  - **`app/`**: Contains all the Angular components, services, and application logic.
    - `app.component.ts`: The root component of the application.
    - `app.config.ts`: Main configuration for the application, including routing and providers.
    - `app.routes.ts`: Defines the application's routes.
  - **`assets/`**: Stores static assets like images, icons, and fonts.
  - **`index.html`**: The main HTML file that is served to the user. Angular injects the application into this file.
  - **`main.ts`**: The main entry point for the application. It bootstraps the `AppComponent`.
  - **`styles.css`**: Global stylesheet for the application.

- **`angular.json`**: The configuration file for the Angular CLI. It defines project settings, build configurations, and more.

- **`blueprint.md`**: A living document that outlines the project's features, design, and development plan. It is updated with each new set of changes.

- **`package.json`**: Lists all the project's dependencies and defines the scripts for running, testing, and building the application.

- **`tailwind.config.js`**: Configuration file for the Tailwind CSS framework, used for styling the application.

- **`tsconfig.json`**: The base TypeScript configuration for the project.
  - **`tsconfig.app.json`**: TypeScript configuration specifically for the application code.
  - **`tsconfig.spec.json`**: TypeScript configuration for the tests.
