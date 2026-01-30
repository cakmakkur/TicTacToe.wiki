## Git Workflow

A git workflow is created to ensure the following steps are executed before a merge into main occures.

First a main.yml file is created in the project at .github/workflows . It ensures the following:

•⁠ Checkout repository – clone code using `actions/checkout@v4`  
•⁠ Set up JDK 21 – install Java 21 with Maven caching  
•⁠ Run Checkstyle – validate code style (`mvn checkstyle:check`)  
•⁠ Build and run tests – clean and execute unit tests (`mvn clean test`)  
•⁠ Build package – create JAR without tests (`mvn -B -DskipTests package`)  
•⁠ Upload JAR artifact – save `target/*.jar` as `tictactoe-jar`