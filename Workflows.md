## Git Workflow

A git workflow is created to ensure the following steps are executed before a merge into main occures.

First a main.yml file is created in the project at .github/workflows . It ensures the following:

•⁠ Checkout repository – clone code using `actions/checkout@v4`  
•⁠ Set up JDK 21 – install Java 21 with Maven caching  
•⁠ Run Checkstyle – validate code style (`mvn checkstyle:check`)  
•⁠ Build and run tests – clean and execute unit tests (`mvn clean test`)  
•⁠ Build package – create JAR without tests (`mvn -B -DskipTests package`)  
•⁠ Upload JAR artifact – save `target/*.jar` as `tictactoe-jar`


## Ticket Workflow

Example workflow for a ticket "****#101 player makes a move****"

* Ticket created according to naming convention we defined (1xx -> feature branches)
* Acceptance criteria for this ticket defined
* Ticket placed in backlog

<img width="841" height="245" alt="Screenshot 2026-02-04 at 11 20 58" src="https://github.com/user-attachments/assets/be48efc1-7e01-4008-aa94-bcca3f8584a8" />

* A new local branch created from the latest main branch and ticket placed under ****Doing****
* Functionality implemented, ticket forwarded to ****Testing****

<img width="1452" height="574" alt="2" src="https://github.com/user-attachments/assets/1cbdbb92-7b18-4024-bd1f-4322b4287b39" />

* * Since we did not have automated tests at this point, ticket has been moved to ****Review**** for manual testing and code review

* Another group member reviewed the code and approved its completeness and correctness.
* Feature branch is merged in main and ticket has been placed under **Done**

<img width="1399" height="623" alt="3" src="https://github.com/user-attachments/assets/059adf5e-81d5-44ff-a78d-ab5fdd98cfb5" />

