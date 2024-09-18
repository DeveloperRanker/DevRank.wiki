# Contribution Guidelines

Thank you for your interest in contributing to **DevRank**! To maintain a high quality of code and collaboration, please follow these guidelines when contributing to the project.

## Table of Contents

- [Getting Started](#getting-started)
- [Code Style Guidelines](#code-style-guidelines)
- [Branching Strategy](#branching-strategy)
- [Issues and Pull Requests](#issues-and-pull-requests)
- [Testing](#testing)
- [Code of Conduct](#code-of-conduct)
- [Contributor License Agreement (CLA)](#contributor-license-agreement-cla)

---

## Getting Started

1. **Fork the Repository**: Start by forking the repository to your GitHub account.
2. **Clone Your Fork**: Clone the forked repository to your local machine:
   ```bash
   git clone https://github.com/yourusername/devrank.git
   cd devrank
   ```
3. **Create a New Branch**: Always create a new branch before making changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

---

## Code Style Guidelines

To ensure consistency and readability across the codebase, please adhere to the following code style guidelines:

1. **Indentation**:
   - Use **1 tab** of space per indentation level for brackets.
   
2. **Naming Conventions**:
   - Variables and methods should use **camelCase** (e.g., `userProfile`).
   - Class names should use **PascalCase** (e.g., `UserProfile`).
   
3. **Line Length**:
   - There is no hard limit on line length, but use **common sense** for readability. Try to keep code concise and break long lines where appropriate.

4. **Comments**:
   - Write clear comments explaining the purpose of the code, especially complex logic.
   - All **public methods** must have comments explaining:
     - **Parameters**: What parameters are expected.
     - **Return Values**: What the method returns.
     - **Description**: What the method does.

5. **File Structure**:
   - Organize files by **type** (e.g., controllers, services, repositories).

6. **Formatting Tools**:
   - We are not enforcing any linting/formatting tools at this time, but you may use them locally for consistency.

---

## Branching Strategy

We use a **feature branch workflow** to ensure clean and traceable development. Follow these branching conventions:

1. **Branch Naming**:
   - `feature/your-feature-name`: For adding new features.
   - `bugfix/your-bugfix-description`: For fixing bugs.
   - `hotfix/your-hotfix-description`: For urgent bug fixes in production.
   
2. **Main Branch**:
   - The `main` branch is the default and should always contain **production-ready code**. 
   - A `develop` branch will be created after the first release.

3. **Pull Requests**:
   - Create pull requests to merge feature branches into `main`.
   - **All pull requests must be reviewed** before merging.
   - Reference the relevant **issue number** in the pull request description (e.g., "Closes #123").

---

## Issues and Pull Requests

1. **Issues**:
   - Before starting work on any task, create or get assigned an **issue**.
   - Label the issue appropriately (e.g., `bug`, `feature`, `enhancement`).

2. **Pull Requests**:
   - Ensure that your code adheres to the project’s **code style** and passes all tests.
   - All pull requests must:
     - Be reviewed by another developer before merging.
     - Reference an issue in the description (e.g., "Closes #123").
   - Include a brief summary of the changes and why they are necessary.

---

## Testing

- All new features and bug fixes must include appropriate **JUnit tests**.
- Ensure that existing tests pass before submitting a pull request.
- Aim for a high level of test coverage to maintain quality and avoid regression bugs.

---

## Code of Conduct

We encourage contributors to follow these basic principles:

- **Be respectful** and courteous to other developers.
- **Collaborate** in a constructive and helpful manner.
- **Use common sense** when engaging in discussions or reviewing code.
- Any inappropriate behavior or language will not be tolerated.

---

## Contributor License Agreement (CLA)

By contributing to DevRank, you agree to sign the **Contributor License Agreement (CLA)**. This ensures that we have the legal rights to distribute your contributions as part of the project. The CLA bot will guide you through this process when you submit a pull request.

---

Thank you for following these guidelines! We appreciate your contributions and look forward to building DevRank together.