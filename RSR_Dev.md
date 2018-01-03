# Welcome to the RSR Developer Documentation

Dev Environment | Dev Process | Feature Dev
:---: | :---: | :---: 
[[/images/database.png]] | [[/images/users.png]] | [[/images/checkmark.png]]
[The Environment for RSR Dev](https://github.com/akvo/akvo-rsr/wiki/RSR_Dev-Environment) | [Akvo RSR Dev Process](https://github.com/akvo/akvo-rsr/wiki/RSR_Dev-Process) | [Feature Development](https://github.com/akvo/akvo-rsr/wiki/RSR_Dev-Features)
Information about the Development environment using Vagrant and how to get this setup on your machine. | Details of the Development Process at Akvo. | Information about the development of features if needed for reference.

## Akvo RSR deployments
* [Latest Live Release Build](http://ci.akvo.org/viewType.html?buildTypeId=RSR_Deploy_Live) - Master Branch
* [Next Release Candidate Build](http://ci.akvo.org/viewType.html?buildTypeId=RSR_Deploy_UAT) - Release/Candidate Branch
* [Current Development Build](http://ci.akvo.org/viewType.html?buildTypeId=RSR_Deploy_Test) - Develop Branch
* [Summary of all RSR build configurations](http://ci.akvo.org/project.html?projectId=RSR&tab=projectOverview)
* Deployment and Status Notifications are provided via the [Akvo Status Page](http://akvo.statuspage.io/)

## Tagging a release with the version number
* Pull the latest master branch to your local machine ``git checkout master``
* Merge the current release from the release/candidate branch ``git pull --no-ff origin release/candidate``
* Add the tag with the release number and name ``git tag -a v2.3.6 -m "Akvo RSR release v2.3.6 (Voavanga)"``
* Push the branch and tags ``git push && git push --tags``
* Update all the remotes ``git remote update``

## Contributing
In the large Akvo RSR has a roadmap defined by the Akvo Foundation, product designs are made in the Akvo product design repo. More focused work are managed via Github and Waffle. Github issues are clustered into Github Milestones which imply a release of Akvo RSR. Issues in the current milestone gets a ready label which makes the issues located in the ready column in Waffle. On the Waffle board issues then are moved from left to right from ready to done.

- In progress - work are performed in a feature branch
- Needs review - there is pull request from the feature branch to develop to be reviewed
- Done - issue merged into develop (not deployed or accepted tested)

### Tools
- [Akvo product design repo](http://github.com/akvo/akvo-product-design)
- [Github Milestones](https://github.com/akvo/akvo-rsr/milestones)
- [Github Issues](http://github.com/akvo/akvo-rsr/issues/)

### Code collaboration
To start work on a feature branch develop, do your work then issue a PR to develop. Before a release we create a release candidate. Once that is tested it get's merged into master and deployed to production.
The flow looks like this:
develop -> feature branch -> develop -> release candidate -> master

'develop' works as integration branch. Work is then performed in feature branches. See [here](https://github.com/akvo/akvo-rsr/wiki/RSR_Dev-Process-GitHub#branches) for naming conventions.

```bash
$ git pull origin develop
$ git checkout -b <branch-name> origin/develop
$ git commit -m "[Fixes #<issue number>] Commit message"
$ git push origin <branch-name>
```


### Front end assets

If we want to make changes to JavaScript files or CSS we need to setup the front end pipeline. The asset pipeline consistes of two modules, Gulp & [Django pipeline](https://django-pipeline.readthedocs.org/en/latest/). Gulp handles watching, transpiling & linting. Django Pipeline takes the transpiled files and depending on the configuration serves them in development mode or bundles them for production usage. For development using the Django config setup in the quick start section we don't need to care about the Django Pipeline part. Pipeline modules is however configured in [40-pipeline.conf](akvo/settings/40-pipeline.conf) & one can utilise it via ./manage.sh collectstatic.

We're using [Gulp](http://gulpjs.com) and the Gulpfile is located in scripts/devhelpers. To be able to run the gulp script Node.js & Gulp needs to be installed. There is a lot of ways to do this, depending on platform and preference. Since OS X is the most common Akvo dev platform here is an example on how to enable the asset pipeline on OS X via [homebrew](http://brew.sh).

```bash
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" # Do realise that this exetues a remote script
$ brew install node
$ npm install --global gulp
$ npm install # installs node modules defined ./package.json (Gulpfile dependencies)
$ gulp watch # watch akvo/rsr/static/scripts-src/ & akvo/rsr/static/styles-src/
```
The Gulp watch task will:

1. compile sass files to css
2. compile jsx files to js
3. run lint on js files

### Tests
```bash
$ ./manage.sh test akvo.rsr
```

### Vagrant data dump/load
data/ includes tools for dumping and loading data from the vagrantbox. The data we talk about is the database (postgres dump) & the user uploaded images & documents.

Both of these scripts are supposed to be executed from the vagrant box as the vagrant user!

#### dump.sh
Will generate a rsr_dump file in ./dump/rsr_dump.<timestamp>.tar.gz.
This file consist of
- db (user uploaded images)
- rsr.dump (Postgres dump)
- rsr.json (Django dump)

#### load.sh
Expects a file ./dump/rsr_dump.tar.gz. This files requires the db directory and the rsr.dump Postgres dump but not the Django data dump.
These scripts are supposed to be run from the vagrant box. The load.sh script expects a file in dump/rsr_dump.tar.gz. Since load.sh adds date to the file a manual rename is needed!

#### simple-load.sh
Only loads new postgres data. Expects a postgres dump in data/dump/rsr.dump

### Django debug toolbar

#### Enabling Django debug toolbar
In the `66_local.conf` the Django debug toolbar (DDT) can be enabled by uncommenting the relevant lines. 

**NOTE**: Provisioning will not work if the debug toolbar is enabled and it's very easy to forget
that it's enabled!

#### Debugging performance issues

DDT comes with a bunch of panels to display information about the currently displayed view, a bunch of information being quite useful to debug performance issues. 

![image](https://user-images.githubusercontent.com/315678/34520381-6142013c-f0ae-11e7-853e-bc7f9bab3c7a.png)

The Time, SQL and Cache panel are particularly of interest when debugging performance related issues.  

As, the names suggests, 
- the Time panel displays information about the total time taken for the page to load
- the SQL panel displays all the SQL queries performed while rendering the current page
- the Cache panel displays information about cache hits and misses

**NOTE**: All the information takes into account only the actions performed within the Django view being used to render the current page.  None of the AJAX requests on that page are included into the statistics displayed by DDT. 

##### SQL Panel - DDT

The SQL panel shows a very useful timeline of all the queries made

![image](https://user-images.githubusercontent.com/315678/34521000-67b91cb4-f0b1-11e7-90d1-367b4b61355f.png)

Clicking on each row in the timeline, expands to show the actual queries, and the Python code which triggered the query. 

![image](https://user-images.githubusercontent.com/315678/34521129-1eeb5dfc-f0b2-11e7-97b7-5eaea5446c87.png)


#### Debugging slow AJAX calls

DDT is quite effective in finding reasons for slowness within the view that's rendering the current page, but apparently not very helpful for debugging performance issues within the AJAX calls made on the page.  How do we debug these?

- First, use the [Network tab of the Developer console](#network-tab---developer-console) to figure out which AJAX calls are slowing things down.
- Then, use the Django Debug Toolbar on the Django Rest Framework UI!  For the slow request identified above, right click and copy the URL and open it in a new tab, without the `format=json` or `format=xml` argument to load up the DRF UI. If you have DDT enabled, it should show up on this page with the statistics for the end-point in question. 
- Debug and improve performance
- Profit!

### Performance improvements

As the data in RSR is growing, we will discover code paths that are slow, and can be optimized. The fixes are usually small - a few missing `select_related` and `prefetch_related` calls.  But, how do we go about finding out why a particular page is slow to load, or an API endpoint is slow to respond? 

The [Django Debug Toolbar](#django-debug-toolbar) along with the Network tab of the Developer console will take you a long way in solving performance issues. 

#### Network tab - Developer Console

![image](https://user-images.githubusercontent.com/315678/34519953-9caac29c-f0ac-11e7-86fe-38b97e0fc099.png)

The developer console can help you see coarsely, the amount of time each request from the page takes.  If a page has multiple API requests to fetch the relevant data, you could identify which one takes the longest, etc., from here. 

![image](https://user-images.githubusercontent.com/315678/34520127-69d50e8a-f0ad-11e7-9cb8-880ba5743f61.png)

### Python style guide
- PEP8 
- line-length (Settled on 100 chars https://github.com/akvo/akvo-rsr/issues/1369)
- landscape