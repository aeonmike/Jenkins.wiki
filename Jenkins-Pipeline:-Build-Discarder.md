
## Build Discarder


In Jenkins, the "Build Discarder" is a feature that helps manage the disk space used by build artifacts over time. It allows you to automatically discard or retain builds based on certain criteria, such as the number of builds to keep or the age of the builds.

Below is an example of how you can configure a simple build discarder in a Jenkins job using the pipeline syntax. This example uses the "Log Rotator" build discarder strategy, which allows you to define build retention policies.

```
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                // Your build steps go here
                echo 'Building...'
            }
        }
    }

    post {
        always {
            // Define the build discarder strategy
            buildDiscarder(logRotator(daysToKeepStr: '7', numToKeepStr: '5'))
        }
    }
}
```
In this example:

* The **logRotator** is used as the build discarder strategy.
* **daysToKeepStr** specifies the number of days to keep the build artifacts. In this case, it's set to 7 days.
* **numToKeepStr** specifies the maximum number of builds to keep. In this case, it's set to 5 builds.

Adjust the values based on your requirements. This configuration will ensure that only the last 5 builds within the last 7 days are retained, and older builds will be automatically discarded.

Note: This is just a basic example, and there are other build discarder strategies available in Jenkins. The specific strategy and configuration you choose may depend on your project's requirements and policies.