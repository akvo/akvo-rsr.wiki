#Welcome to the RSR Developer Documentation

Dev Environment | Dev Process | Feature Dev
:---: | :---: | :---: 
[[/images/database.png]] | [[/images/users.png]] | [[/images/checkmark.png]]
[The Environment for RSR Dev](https://github.com/akvo/akvo-rsr/wiki/RSR_Dev-Environment) | [Akvo RSR Dev Process](https://github.com/akvo/akvo-rsr/wiki/RSR_Dev-Process) | [Feature Development](https://github.com/akvo/akvo-rsr/wiki/RSR_Dev-Features)
Information about the Development environment using Vagrant and how to get this setup on your machine. | Details of the Development Process at Akvo. | Information about the development of features if needed for reference.


### Akvo RSR deployments:
* [Latest Live Release Build](http://ci.akvo.org/viewType.html?buildTypeId=RSR_Deploy_Live) - Master Branch
* [Next Release Candidate Build](http://ci.akvo.org/viewType.html?buildTypeId=RSR_Deploy_UAT) - Release/Candidate Branch
* [Current Development Build](http://ci.akvo.org/viewType.html?buildTypeId=RSR_Deploy_Test) - Develop Branch
* [Summary of all RSR build configurations](http://ci.akvo.org/project.html?projectId=RSR&tab=projectOverview)
* Deployment and Status Notifications are provided via the [Akvo Status Page](http://akvo.statuspage.io/)

### Tagging a release with the version number

* Pull the latest master branch to your local machine ``git checkout master``
* Merge the current release from the release/candidate branch ``git pull --no-ff origin release/candidate``
* Add the tag with the release number and name ``git tag -a v2.3.6 -m "Akvo RSR release v2.3.6 (Voavanga)"``
* Push the branch and tags ``git push && git push --tags``
* Update all the remotes ``git remote update``