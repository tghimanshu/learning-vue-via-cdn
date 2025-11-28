# Future Plan (Phase 2)

This document outlines the proposed roadmap for the next phase of the project. Phase 1 focused on understanding Vue.js fundamentals using a CDN link. Phase 2 aims to transition into a more professional and scalable development environment.

## 1. Transition to Build Tools

### Move to Vite or Vue CLI
- **Goal**: Adopt a modern build tool to enable single-file components (`.vue` files), hot module replacement, and efficient bundling.
- **Action**: Initialize a new project using `npm init vue@latest` (Vite).

### Single File Components (SFCs)
- **Goal**: Decompose the monolithic `index.html` into reusable components (e.g., `App.vue`, `AnimeList.vue`, `Counter.vue`).
- **Benefit**: Better code organization, reusability, and scoped CSS.

## 2. Enhanced Features

### Component Communication
- Implement `props` to pass data from parent to child components.
- Implement `$emit` to send events from child to parent.

### Routing (Vue Router)
- **Goal**: Create a Single Page Application (SPA) with multiple views.
- **Action**: Install `vue-router` and separate the "Main App" and "Exercise 01" into distinct routes/pages.

### State Management (Pinia)
- **Goal**: Manage global state more effectively, especially if the app grows complex.
- **Action**: Introduce Pinia for centralized state management instead of relying solely on local component state.

## 3. Styling and UI

### CSS Framework
- Integrate a utility-first framework like **Tailwind CSS** or a component library like **Vuetify** or **Element Plus** to improve the UI.

## 4. Testing

### Unit Testing
- Set up **Vitest** or **Jest** to write unit tests for components and logic (e.g., testing the increment logic or computed properties).

### End-to-End Testing
- Use **Cypress** or **Playwright** to test the application flows in a real browser environment.

## 5. Deployment

### CI/CD Pipeline
- Set up a GitHub Actions workflow to automatically build and test the application on push.

### Hosting
- Deploy the application to a static hosting provider like **Netlify**, **Vercel**, or **GitHub Pages**.
