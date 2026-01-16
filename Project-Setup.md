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
- **JDK:** OpenJDK 20  **has to be adapted!!!!!!!!!!!!!!!!**
- **Project location:** Local IntelliJ project directory

This setup generates a standardized Maven project structure and enables easy integration with testing and CI/CD pipelines.

**Im bild stimmt der JDK nicht mit dem eigentlich verwendeten überein, Screenshot muss angepasst werden**
<img width="804" height="731" alt="image" src="https://github.com/user-attachments/assets/d878fc53-948c-4230-a544-fb024fae7cda" />

(Screenshot shows Maven Archetype selected, project name `TicTacToe`, selected JDK, and archetype `maven-archetype-quickstart`)

---

## Maven Project Structure

After project creation, Maven generated the default directory structure:

**Add project structure screenshot**
(Screenshot shows `src/main/java`, `src/test/java`, and `pom.xml`)

This structure separates production code from test code and follows Maven best practices.

---

## Local Git Initialization

The Git repository was **initialized manually after the project was created**.

Steps performed:
1. Initialize a new Git repository (git init)

**was mach gut init gemacht wurde**
2. Add all project files 
3. Create the initial commit

This approach provides full control over version history from the beginning of the project.

**Screenshot required:**
- Terminal or IDE Git view showing the initial commit  
(Screenshot displays the first commit on the `main` branch)

---


++ continue writing here ++


## Initial Project State

After completing the setup:
- The Maven project builds successfully
- The initial version is available on the `main` branch
- The Kanban board is ready to track user stories
- The repository is prepared for CI/CD integration **is it? Haben wir dafür schon etwas einstellen müssen oder ist es einfach so?**

This setup provides a clean and professional foundation for implementing the project requirements.
