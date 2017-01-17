![Prison](https://static.mc-prison.tech/assets/images/banner.png)

[![User Documentation](https://static.mc-prison.tech/assets/images/docs_user.png)](User Documentation)
[![Developer Documentation](https://static.mc-prison.tech/assets/images/docs_dev.png)](Developer Documentation)

# Developer documentation

Welcome to the Prison Developer Documentation page. Here you will find useful information on how to develop your own modules for Prison 3.

## Pages

1. [Introduction](https://github.com/MC-Prison/Prison/wiki/Creating-Modules)
2. [Create a module](https://github.com/MC-Prison/Prison/wiki/Creating-a-Module)
3. [The module manager](https://github.com/MC-Prison/Prison/wiki/The-Module-Manager)

## Download prison
While it is recommended that you use a release, developers may want to build our Work-In-Progress GitHub repository. To do this, we've made a tool called PrisonBuild (it can be downloaded [here](https://github.com/MC-Prison/Prison/raw/prisonbuild/prisonbuild.jar)).

Usually, the latest Prison commit is automatically built with Jenkins. If the Jenkins build is failing, PrisonBuild will not work!

This tool assumes you have your JAVA_HOME variable set to your JDK location, you have your GRADLE_HOME variable set to your Gradle installation location and that you have git installed and in your path.

Once you've downloaded PrisonBuild, run this command in a new, empty directory that has prisonbuild.jar in it.

    java -jar PrisonBuild.jar

This will build the latest commit of Prison, and output it to `Spigot.zip` and `Sponge.zip`. Extract the correct archive for the correct platform! Enjoy!

## Development build status

API: [![Build Status](http://dmp9software.co.uk/jenkins/job/Prison/job/Prison/badge/icon)](http://dmp9software.co.uk/jenkins/job/Prison/job/Prison)

Mines: [![Build Status](http://dmp9software.co.uk/jenkins/job/Prison/job/Prison%20Mines/badge/icon)](http://dmp9software.co.uk/jenkins/job/Prison/job/Prison%20Mines)

Ranks: [![Build Status](http://dmp9software.co.uk/jenkins/job/Prison/job/Prison%20Ranks/badge/icon)](http://dmp9software.co.uk/jenkins/job/Prison/job/Prison%20Ranks)

Cells: [![Build Status](http://dmp9software.co.uk/jenkins/job/Prison/job/Prison%20Cells/badge/icon)](http://dmp9software.co.uk/jenkins/job/Prison/job/Prison%20Cells)