
## Project Scope
The application implements the following core features:
- Players can make valid moves on a 3x3 game board
- The current game state is displayed after each move
- The game detects wins, losses, and draws
- Players can start a new game after the current one ends

All features are derived from defined User Stories and managed through a Kanban board.

---

## Tools & Technologies
- Programming Language: Java
- Build Tool: Maven
- Version Control: Git & GitHub
- Project Management: GitHub Projects (Kanban Board)
- CI/CD: GitHub Actions
- Testing: JUnit
- Documentation: GitHub Wiki

---


## Git Branch Naming Convention

To keep the repository structured and easy to understand, we follow a consistent branch naming scheme.

Format:
`feature/<id>-<short-description>`

### Branch Types

| Type | Purpose | Example |
|------|---------|---------|
| `feature/`  | New functionality | `feature/login-form` |
| `bugfix/`   | Bug fix | `bugfix/navbar-overflow` |
| `hotfix/`   | Critical production fix | `hotfix/payment-crash` |
| `refactor/` | Code improvement without new feature | `refactor/user-service` |
| `test/` | Tests hinzufügen/ändern | `test/login-service` |