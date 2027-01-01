# Getting Started with ShiftMate

## Prerequisites

Before working on this project, ensure the following
tools are installed:

- Node.js
- npm
- Git
- Visual Studio Code or another code editor
- NVM (recommended)

## Clone the Repository

Clone the ShiftMate repository to your local machine.

```bash
git clone https://github.com/BilawalHassanF19csc17/shiftmate.git
cd shiftmate
```
- frontend/ - Planned directory for the user interface and client-side logic.
- backend/ - Planned directory for server-side logic and APIs.

## Development Environment

ShiftMate uses Node.js for JavaScript execution
and npm for dependency management.

NVM is used to manage Node.js versions and maintain
a consistent development environment.

To verify the installed tools, run:

```bash
node -v
npm -v
git --version
nvm --version
```

## Project Structure

- frontend/ - User interface and client-side logic.
- backend/ - Server-side logic and APIs.
- docs/ - Project documentation.
- .gitignore - Files and directories excluded from Git tracking.
- .nvmrc - Specifies the required Node.js version.
- README.md - Project overview and general information.

## Node.js Version

This project uses Node.js v24.24.0.

To install and activate the project's Node.js version,
run the following commands from the project root:

```bash
nvm install
nvm use
```

## Git Workflow

1. Create a new branch from main.
2. Implement the required changes.
3. Review and test the changes.
4. Stage and commit the changes.
5. Push the branch to GitHub.
6. Create a pull request.
7. Review the changes and resolve any issues.
8. Merge the approved pull request into main.