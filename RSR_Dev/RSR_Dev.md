#Welcome to the RSR Developer Documentation

Dev Environment | Dev Process | Feature Dev
:---: | :---: | :---: 
[[/images/database.png]] | [[/images/users.png]] | [[/images/checkmark.png]]
[About RSR APIs](http://akvo.org/blog/how-to-use-the-akvo-rsr-api/) | [RSR Read API Documentation](https://github.com/akvo/akvo-rsr/wiki/RSR_Partner-API-Read) | [RSR Write API Documentation](https://github.com/akvo/akvo-rsr/wiki/RSR_Partner-API-Write)
Information about the RSR APIs and how they can be used. | How to collect information from RSR to visualise or publish in your own way. | How to deliver information to RSR for creation of projects or portfolio data.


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