# Project Setup

This page describes the initial setup of the TicTacToe Java project, including repository creation, project management configuration, local development setup, and branch protection.  
The goal of this setup is to establish a clean and professional foundation for collaborative software development.

---

## GitHub Repository Creation

A new **public GitHub repository** was created to host the project source code and documentation.

++ continue writing here ++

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

## Local Git Initialization

The Git repository was **initialized manually after the project was created**.

Steps performed:
1. Initialize a new Git repository -> git init
2. Add all project files -> git add .
3. Create the initial commit -> git commit -m "initial commit"
4. Push the initial commit -> git push (-u origin main)

<img width="912" height="299" alt="Screenshot 2026-01-23 at 11 14 48" src="https://github.com/user-attachments/assets/d56f3b1c-8ec7-471e-af55-49ab23e09b08" />

---


++ continue writing here ++


## Initial Project State

After completing the setup:
- The Maven project builds successfully
- The initial version is available on the `main` branch
- The Kanban board is ready to track user stories
- The repository is prepared for CI/CD integration **is it? Haben wir dafür schon etwas einstellen müssen oder ist es einfach so?**

