# Learning Vue using CDN

## Purpose

This repository is dedicated to learning the fundamentals of [Vue.js](https://vuejs.org/) (specifically Vue 3) using a Content Delivery Network (CDN) approach. This method allows for a quick setup without the need for complex build tools like Webpack or Vite, making it ideal for beginners to grasp the core concepts of the framework.

The project demonstrates:
- **Reactive Data**: How to create and bind data to the DOM.
- **Directives**: Usage of `v-if`, `v-else`, `v-for`, `v-bind`, and `v-on`.
- **Event Handling**: Capturing and responding to user interactions.
- **Two-way Data Binding**: Using `v-model` for form inputs.
- **Computed Properties**: Creating dynamic properties derived from state.
- **Watchers**: reacting to side effects when data changes.

## Prerequisites

To use this project, you only need:
- A modern web browser (Chrome, Firefox, Safari, Edge).
- A text editor (VS Code, Sublime Text, etc.) if you wish to modify the code.

## Installation

No installation is required. Since the project uses Vue via CDN, you do not need to install `npm` packages or run a local server.

## Usage

### 1. Main Application (`index.html`)

This file contains the main demonstration of Vue concepts.

**How to run:**
1. Navigate to the repository folder on your machine.
2. Open `index.html` in your web browser (double-click the file).

**Features to explore:**
- **Text Interpolation**: See the "Hello Vue World!" message.
- **Conditionals**: Observe how the message display changes based on its length.
- **Loops**: View the list of anime titles.
- **Counters**:
    - Enter a number in the input box.
    - Click "Increment" to update the counter.
    - Watch the title change to "Yo - About to spam messages" when the count exceeds 10.
    - Notice " too long" appended to the message as you increment.

### 2. Exercise 01 (`exercise_01.html`)

A simpler example focusing on list rendering.

**How to run:**
1. Open `exercise_01.html` in your web browser.

**Features:**
- Displays a list of characters (Naruto).
- Shows "There are no characters" if the list is empty (can be tested by modifying the code).

## Project Structure

- `index.html`: The core learning file with extensive examples and documentation.
- `exercise_01.html`: A practice file for specific exercises.
- `README.md`: This documentation file.
- `FUTURE_PLAN.md`: Roadmap for future enhancements.

## Resources

- [Vue.js 3 Documentation](https://vuejs.org/guide/introduction.html)
- [Unpkg](https://unpkg.com/) (CDN provider)
