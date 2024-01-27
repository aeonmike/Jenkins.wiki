## What is a Jenkins Freestyle Project?

Jenkins freestyle projects allow users to automate simple jobs, such as running tests, creating and packaging applications, producing reports, or executing commands. Freestyle projects are repeatable and contain both build steps and post-build actions.

## Step 1: Create a New Freestyle Project

1. Click the New Item link on the left-hand side of the Jenkins dashboard.

## Click the New Item link on the left-hand side of the Jenkins dashboard

2. Enter the new project's name in the Enter an item name field and select the Freestyle project type. Click OK to continue.

## Enter the project name, select the project type, and click OK to confirm

3. Under the General tab, add a project description in the Description field.

## Add a Jenkins project description

Step 2: Add a Build Step

1. Scroll down to the Build section.

2. Open the Add build step drop-down menu and select Execute Windows batch command.

## Select Execute Windows batch command from the Add build step drop-down menu

3. Enter the commands you want to execute in the Command field. For this tutorial, we are using a simple set of commands that display the current version of Java and Jenkins working directory:

```
java -version
dir
```

4. Click the Save button to save changes to the project.

## Save changes to the project

## Step 3: Build the Project

1. Click the Build Now link on the left-hand side of the new project page.

## Use the Build Now link to build the a new project version

2. Click the link to the latest project build in the Build History section.

## Click the link to open the latest build version

3. Click the Console Output link on the left-hand side to display the output for the commands you entered.

## Click the link to open the build console output

4. The console output indicates that Jenkins is successfully executing the commands, displaying the current version of Java and Jenkins working directory.

## Jenkins project console output

