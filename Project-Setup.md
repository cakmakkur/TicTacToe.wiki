# Project Setup

This page describes the initial setup of the TicTacToe Java project, including repository creation, project management configuration, local development setup, and branch protection.  
The goal of this setup is to establish a clean and professional foundation for collaborative software development.

---

## Java Maven Project Creation

The project was created using **IntelliJ IDEA** and the **Maven Archetype generator**.

The following configuration was used:
- **Project type:** Maven Archetype
- **Archetype:** `maven-archetype-quickstart`
- **Project name:** TicTacToe
- **JDK:** Temurin 21
- **Project location:** Local IntelliJ project directory

This setup generates a standardized Maven project structure and enables easy integration with testing and CI/CD pipelines.

<img width="653" height="414" alt="image" src="https://github.com/user-attachments/assets/6647340f-9cb2-445a-b772-8dd2f7330a8d" />

(Screenshot shows Maven Archetype selected, project name `TicTacToe`, selected JDK, and archetype `maven-archetype-quickstart`)

---

## Maven Project Structure

After project creation, Maven generated the default directory structure:

<img width="287" height="302" alt="image" src="https://github.com/user-attachments/assets/154ada9b-1d1d-4537-bff0-118478497720" />

(Screenshot shows `src/main/java`, `src/test/java`, and `pom.xml`)

This structure separates production code from test code and follows Maven best practices.

---

## Git Repository Initialization

Steps performed:
1. A new GitHub repository was created to host the project source code and documentation
2. Initialize a new local Git repository -> git init
3. Add all project files -> git add .
4. Create the initial commit -> git commit -m "initial commit"
5. Push the initial commit -> git push (-u origin main)

<img width="912" height="299" alt="Screenshot 2026-01-23 at 11 14 48" src="https://github.com/user-attachments/assets/d56f3b1c-8ec7-471e-af55-49ab23e09b08" />

---

## Branch Protection for main Branch

The ⁠ main ⁠ branch was protected to enforce a controlled development workflow.

The following rules were applied:

* ⁠Direct pushes to ⁠ main ⁠ are not allowed
* ⁠All changes must be merged via pull requests
* ⁠Automated checks must pass before merging

This guarantees code quality and prevents unreviewed changes from being merged.

⁠Branch protection rules in GitHub repository settings  
 
<img width="825" height="657" alt="Screenshot 2026-01-23 at 11 26 37" src="https://github.com/user-attachments/assets/c27fa9e3-3381-40d0-8abb-ac4af8bbab07" />
<img width="852" height="666" alt="Screenshot 2026-01-23 at 11 26 44" src="https://github.com/user-attachments/assets/f6cb142e-ead1-4ed5-81ff-2b78677d8b81" />


main.yml file is created at .github/workflows that ensures:

•⁠ Checkout repository – clone code using `actions/checkout@v4`  
•⁠ Set up JDK 21 – install Java 21 with Maven caching  
•⁠ Run Checkstyle – validate code style (`mvn checkstyle:check`)  
•⁠ Build and run tests – clean and execute unit tests (`mvn clean test`)  
•⁠ Build package – create JAR without tests (`mvn -B -DskipTests package`)  
•⁠ Upload JAR artifact – save `target/*.jar` as `tictactoe-jar`


## Initial Project State

After completing the setup:
- The Maven project builds successfully
- The initial version is available on the `main` branch
- The Kanban board is ready to track user stories
- The repository is prepared for CI/CD integration **is it? Haben wir dafür schon etwas einstellen müssen oder ist es einfach so?**

