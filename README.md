# Vehicle Intelligent System – Continuous Integration (CI)

A web-based Vehicle Intelligent System developed using frontend and backend technologies. This project is organized into separate frontend and backend applications to support modular development and maintenance.

This repository includes a GitHub Actions Continuous Integration (CI) workflow to automatically validate frontend and backend code whenever changes are pushed or pull requests are created.

## Project Structure

```text
Vehicle-intelligent-System-CI/
│
├── frontend/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
└── README.md
```

## Technologies Used

### Frontend

- JavaScript
- Node.js and npm
- ESLint

### Backend

- Node.js
- JavaScript
- npm

### DevOps

- Git and GitHub
- GitHub Actions
- YAML
- Continuous Integration (CI)

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- [Node.js](https://nodejs.org/)
- npm
- [Git](https://git-scm.com/)

### Clone the Repository

```bash
git clone https://github.com/it24102858/Vehicle-intelligent-System-CI.git
```

Navigate to the project directory:

```bash
cd Vehicle-intelligent-System-CI
```

### Install Frontend Dependencies

```bash
cd frontend
npm install
```

### Install Backend Dependencies

```bash
cd ../backend
npm install
```

## Running the Application

### Start the Frontend

```bash
cd frontend
npm start
```

### Start the Backend

```bash
cd backend
npm run dev
```

The frontend and backend should be started in separate terminal windows.

> Note: The available scripts may vary depending on the configuration in each `package.json` file.

## Continuous Integration (CI)

This project uses GitHub Actions to automate code validation.

The CI workflow is located at:

```text
.github/workflows/ci.yml
```

### CI Workflow Triggers

The workflow runs automatically when:

- Code is pushed to the `main` branch.
- A pull request is created targeting the `main` branch.

### Frontend CI

The frontend CI job performs the following checks:

1. Checks out the source code.
2. Sets up Node.js.
3. Installs frontend dependencies.
4. Runs ESLint.
5. Builds the frontend application.

### Backend CI

The backend CI job performs the following checks:

1. Checks out the source code.
2. Sets up Node.js.
3. Installs backend dependencies.
4. Checks JavaScript syntax.

### CI Workflow

```text
Developer
   |
   | Push / Pull Request
   v
GitHub Repository
   |
   v
GitHub Actions
   |
   +----------------------+
   |                      |
   v                      v
Frontend CI            Backend CI
   |                      |
   v                      v
Install Dependencies   Install Dependencies
   |                      |
   v                      v
Run ESLint            Check JavaScript Syntax
   |
   v
Build Frontend
   |
   v
CI Results
```

## Purpose of CI

The purpose of implementing Continuous Integration is to:

- Automatically validate code changes.
- Detect errors before merging changes.
- Maintain frontend code quality.
- Verify frontend build functionality.
- Check backend JavaScript syntax.
- Improve development workflow reliability.

## Future Improvements

- Add automated backend tests.
- Add frontend unit tests.
- Improve backend validation.
- Implement Continuous Deployment (CD).
- Deploy the application to a cloud platform.

## Author

Ruditha Yukthika

IT Undergraduate | DevOps Learner
