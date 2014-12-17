We have information on a range of subjects including:

- [RSR Product Documentation](https://github.com/akvo/akvo-rsr/master/wiki-docs/docs/RSR%20Documentation)
- [RSR Features](https://github.com/akvo/akvo-rsr/tree/master/docs/RSR%20Features)
- [RSR Development Status](https://github.com/akvo/akvo-rsr/tree/master/docs/RSR%20Development%20Status)
- [RSR Developer Documentation](https://github.com/akvo/akvo-rsr/tree/master/docs/RSR%20Developer%20Documentation)
- [The Akvo Platform](http://www.akvo.org/blog/?p=4822)
- [Akvo RSR Support](http://rsrhelp.akvo.org) (Tender)
- [[RSR to IATI Mapping and Codelist]]

To check out all of our documentation including instructions on how to contribute to the Documentation Effort for RSR, please visit the Docs section of our [Github Repository](https://github.com/akvo/akvo-rsr/tree/master/docs).

### Akvo RSR deployments:
* [Latest Live Release Build](http://ci.admin.akvo-ops.org/viewType.html?buildTypeId=RSR_Deploy_Live) - Master Branch
* [Next Release Candidate Build](http://ci.admin.akvo-ops.org/viewType.html?buildTypeId=RSR_Deploy_UAT) - Release/Candidate Branch
* [Current Development Build](http://ci.admin.akvo-ops.org/viewType.html?buildTypeId=RSR_Deploy_Test) - Develop Branch
* [Summary of all RSR build configurations](http://ci.admin.akvo-ops.org/project.html?projectId=RSR&tab=projectOverview)
* Deployment and Status Notifications are provided via the [Akvo Status Page](http://akvo.statuspage.io/)

### Tagging a release with the version number

* Pull the latest master branch to your local machine ``git checkout master``
* Merge the current release from the release/candidate branch ``git pull --no-ff origin release/candidate``
* Add the tag with the release number and name ``git tag -a v2.3.6 -m "Akvo RSR release v2.3.6 (Voavanga)"``
* Push the branch and tags ``git push && git push --tags``
* Update all the remotes ``git remote update``