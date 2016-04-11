_Last updated:_ Monday 11th of April, by [@KasperBrandt](https://github.com/KasperBrandt)

## Next release
* _Name:_ v3.13 Quito
* _Planned for:_ Monday 9th of May
* _Overview of issues:_ [GitHub milestone overview](https://github.com/akvo/akvo-rsr/milestones/3.13%20Quito)

### Improvements for the project editor
Several small bugs will be fixed in the project editor. Especially the "Add new organisation" pop-up does not always function as it should. In addition, some small new feature requests, such as a year selection in the calendar, will be added.

### Increase performance of IATI export
Creating an IATI XML file with more than approximately 70 projects will crash. Therefore the performance and stability of the IATI export will be improved so that it can handle any number of projects.

### Additional alignment to IATI
Some fields have a subset of the possibilities of IATI, such as the number of currencies on project level (currently only Euros and US Dollars) or the number of languages. These will be increased to correspond to IATI, and project pages will be updated to correspond with the filled in data.

## Following release
* _Name:_ v4.0 Anthophora ursina
* _Planned for:_ Monday 20th of June
* _Overview of issues:_ [GitHub milestone overview](https://github.com/akvo/akvo-rsr/milestones/4.0%20Anthophora%20ursina)

### RSR restructure
We are planning to restructure RSR so that the focus lies more on the most important aspect of RSR: projects. This will mean that updates and organisation will be less prominently visible on RSR. In addition, MyRSR will receive an update so that the distinction between front-end (project list and pages) and back-end (MyRSR) is more clear.

### User roles and permissions
RSR's current user roles and permissions are all centered around organisations. Once you are an admin of an organisation, you have access to all projects of that organisation. However, the user roles and permissions will be restructured so that it also becomes possible to give users access to a subset of an organisation's projects.

### Notifications
A notification service will be implemented, making it possible to subscribe to different actions of a project or sending reminders to users who need to fill in project or results data.

### Simplify the user registration process
When a user currently registers, he or she needs to first verify their email through a link in an email and afterwards select an organisation to join. However, this process is cumbersome and some users forgot to link their account to an organisation. So we will simplify this process, as well as the 'invite user' functionality.

### Translations
We aim to have RSR fully translated to at least French and Spanish in this release. Currently, we do have a language picker and some translations, but we do not have translations for a large part of RSR.

## Later release
* _Name:_ v4.1 Bombus auricomus
* _Planned for:_ Monday 1st of August
* _Overview of issues:_ [GitHub milestone overview](https://github.com/akvo/akvo-rsr/milestones/4.1%20Bombus%20auricomus)

### Back-end maintenance period
In order to keep RSR stable and functioning properly, a maintenance period is needed. These will mainly be back-end operations that will have no visible impact on RSR, except for some possible performance improvements. The items on the list for the maintenance are:

- Upgrade to Python 3.x
- Upgrade to Django 1.9
- Move RSR's API to SSL (HTTPS)
- Remove all jQuery