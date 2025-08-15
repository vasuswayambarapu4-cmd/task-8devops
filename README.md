# task-8devops
Prepare your Environment
Prerequisites:

Install Java JDK 8 or 11.

Install Maven.

Install Jenkins (locally or via Docker).

Install Git (optional).

2. Create the Java Application
Directory Structure:

Make a folder (e.g., hello-java-maven).

Inside, create:

src/main/java/HelloWorld.java

pom.xml
Start Jenkins
If using Docker:

shell
docker run -p 8080:8080 jenkins/jenkins:lts
Open Jenkins in your browser at http://localhost:8080.

4. Configure Maven in Jenkins
Go to Manage Jenkins ➝ Global Tool Configuration.

Add Maven (e.g., version 3.8.6). Provide a name (e.g., Maven 3.8.6).

5. Create a Jenkins Freestyle Job
On the Jenkins dashboard, click New Item.

Enter a job name, select Freestyle project, then click OK.

In Source Code Management, point to your code (local folder or Git repo).

In the Build section:

Click Add build step ➝ Invoke top-level Maven targets.

Set Goals: clean package

6. Run the Job
Click Save.

On the project page, click Build Now.

7. Check Output
Click the build (on left panel under “Build History”).

Click Console Output.

Confirm you see “BUILD SUCCESS”.

8. Submission
Take a screenshot of the successful build output.

Create a GitHub repository.

Add your code, screenshots, and a short README.md.

Submit your repo link as instructed
