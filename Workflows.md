## Git Workflow

A git workflow is created to ensure the following steps are executed before a merge into main occures.

First a main.yml file is created in the project at .github/workflows . It ensures the following:

•⁠ Checkout repository – clone code using `actions/checkout@v4`  
•⁠ Set up JDK 21 – install Java 21 with Maven caching  
•⁠ Run Checkstyle – validate code style (`mvn checkstyle:check`)  
•⁠ Build and run tests – clean and execute unit tests (`mvn clean test`)  
•⁠ Build package – create JAR without tests (`mvn -B -DskipTests package`)  
•⁠ Upload JAR artifact – save `target/*.jar` as `tictactoe-jar`


## Example Workflow of Processing a Ticket

Example workflow for a ticket "****#101 player makes a move****"

* Ticket created according to naming convention we defined (1xx for feature branches)
* Acceptance criteria for this ticket defined

<img width="841" height="245" alt="Screenshot 2026-02-04 at 11 20 58" src="https://github.com/user-attachments/assets/f31f9252-f205-4622-8268-06f9f165ce51" />


* Ticket placed in * Backlog

<img width="1413" height="363" alt="1" src="https://github.com/user-attachments/assets/0f685246-dc34-42cd-afd7-e0f94bb5bb66" />

* A new local branch created from the latest main branch and ticket placed under ****Doing****
* Functionality has been implemented
* Ticket has been forwarded to ****Testing****

<img width="1452" height="574" alt="2" src="https://github.com/user-attachments/assets/1cbdbb92-7b18-4024-bd1f-4322b4287b39" />

* Since we did not have automated tests at this point, ticket has been moved to ****Review**** for manual testing and code review
* Pull request has been created on github
* Another group member has been assigned as reviewer
* Other group member reviewed the code and approved its completeness and correctness. (At this point, an incomplete or wrong code would require reviewer's comment and assignee's fix and re-push. This step was not necessary for this example)
* Feature branch is merged in main and ticket has been closed and placed under **Done**

<img width="1399" height="623" alt="3" src="https://github.com/user-attachments/assets/059adf5e-81d5-44ff-a78d-ab5fdd98cfb5" />

* We pulled the new state of the main branch and merged it into our existing in-progress-branches