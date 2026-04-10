# React Testing Practice

This project is a dedicated workspace for learning and practicing **React Testing** using modern tools and best practices.

## Learning Objectives

The primary goal of this project was to master:
- **Unit Testing** React components with **Jest**.
- **Integration Testing** using **React Testing Library (RTL)**.
- Querying elements using `screen` and various ARIA roles.
- Simulating user interactions with `@testing-library/user-event`.
- Mocking functions and props to verify component behavior.

## Key Features Tested

- **UserForm**: Testing input interactions, form submission, and clearing inputs after submission.
- **UserList**: Verifying successful rendering of lists and data consistency across table rows.
- **Component Coordination**: Ensuring parent components correctly handle events from child components.

## Tech Stack

- **React**: Frontend framework.
- **Jest**: Test runner and assertion library.
- **React Testing Library**: Tooling for testing components as users would interact with them.
- **User Event**: For more realistic simulation of browser interactions.

## Getting Started

### Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed.

### Installation

1. Clone the repository.
2. Install dependencies:
   ```bash
   npm install
   ```

### Running Tests

To launch the test runner in interactive watch mode:
```bash
npm test
```

### Starting the App

To run the application in development mode:
```bash
npm start
```
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.
