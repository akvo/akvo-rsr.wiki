_Last updated:_ Wednesday 27th of January, by [@KasperBrandt](https://github.com/KasperBrandt)

## Next release
* _Name:_ v3.10 Nouakchott
* _Planned for:_ Monday 1st of February
* _Overview of issues:_ [GitHub milestone overview](https://github.com/akvo/akvo-rsr/issues?q=milestone%3A%223.10+Nouakchott%22)

### New 'My reports' section in MyRSR
A new section will be added in MyRSR, accessible for anyone who is logged in. In this section, it will be possible to select a reporting template and a format in which the report can be downloaded. The reporting templates are pre-made by Akvo staff, and we will continuously improve existing reports and create new reports. 

The initial version will support the following reports:
* Projects overview (an overview of all projects of an organisation)
* Data quality overview (performs several checks on every project of an organisation)
* Results and indicators overview (an overview of the results framework of a project)

### Improved IATI import
Our IATI import will largely be rewritten in order to be able to handle bigger IATI files, scheduled imports and custom implementations for some of our partners such as Cordaid and ICCO.

### Validation sets in the project editor
The project editor will support 'validation sets'. A validation set is a set of rules that make fields in the project editor either mandatory or hidden. Per project it will be possible to select whether all IATI fields should be made mandatory, or just RSR fields, for example. It also allows partners to have a project editor with custom settings for their projects.

### Private projects
A new option in the project editor will be available for superusers: private project. When a project is set to private, it will not appear in the public projects list nor will the project page be accessible for the public. Only when a user is logged in and has the rights to edit the project, it will be visible in their 'My projects' list in MyRSR and can the project page be accessed.

### Invite users
From the 'Users management' page in MyRSR, it will be possible to invite users to RSR. An email address, organisation and user role need to be filled in per invited user. If the user is not registered in RSR yet, he or she will receive an activation email with a link to fill in additional account details (first and last name, and a password). Otherwise, the user will receive an email notification that he or she has been added to a certain organisation.

#### ... and some smaller features
* Character limits for most description fields will be removed. For some fields, like the project title, the number of characters will be increased.
* The 'My organisations' part on the  'My details' page is renewed, making it possible to search on organisations' long and short name. In addition, a user can now also remove him or herself from an organisation, as this was not possible before.
* Target and indicator values did not always show up on 'Results' section of the project overview page. This will be fixed.
* A fix for multiple keyword logos on a project page, since they did not display correctly.
* In the IATI export, the reporting organisation was exported as a 'participating organisation'. This was a bug and will be fixed.

## Future releases
* _Name:_ v3.11 Ouagadougou
* _Planned for:_ Wednesday 24th of February
* _Overview of issues:_ [GitHub milestone overview](https://github.com/akvo/akvo-rsr/issues?q=milestone%3A"3.11+Ouagadougou")

### MyRSR overhaul
The main focus of this release will be the addition of 'My results' in MyRSR. We've been adding more functionality and sections to MyRSR lately, an overhaul of the MyRSR menus is also needed for this.

The 'My results' section will provide users with the ability to add data to the result frameworks of their projects. Once data has been submitted, this will have to be approved by an PME manager (a new role that will be introduced in this release). Once data has been approved, it can be published to the project page, where an overview of the results framework will be displayed.

----------------------

* _Name:_ v3.12 Pyongyang
* _Planned for:_ Wednesday 16th of March
* _Overview of issues:_ [GitHub milestone overview](https://github.com/akvo/akvo-rsr/milestones/3.12%20Pyongyang)

### Results framework on project page
When the current implementation of the results framework has been moved to MyRSR, we will create a new front-end for the 'Results & indicators' section on the project page.

### IATI v2.02
The latest release of IATI, v2.02, will be incorporated into RSR. All fields will be incorporated and the project editor, IATI import, IATI export, and the full data report will be updated.