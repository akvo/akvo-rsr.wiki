### IATI Activities <iati-activities>
This node contains information about the data set and is not directly mapped to elements within the RSR data structure.

### IATI Activity <iati-activity>
This node contains activity level information that is mapped to the project level within RSR. The only addition to IATI is the Publishing Status from RSR.

[Codelist info](https://github.com/akvo/akvo-rsr/wiki/RSR-to-IATI-Codelist#publishing-status)

### Reporting Organisation <reporting-org>
Within RSR the reporting org is predominantly the "Support Partner". We are working on a migration of this information to use the Content Owner identifier for projects instead.

When converting data to RSR, the Content Owner and the Support Partner will be populated from the Reporting Organisation.

### Title <title>
Title fields within RSR are restricted to 45 charatcers. We also require a subtitle for the project that can be up to 75 characters long. With the use of the namespace we can accomodate both of these fields within the Title node.

[Codelist info](https://github.com/akvo/akvo-rsr/wiki/RSR-to-IATI-Codelist#subtitle)

### Description <description>
The description section is where we have the most customisation to the IATI standard from RSR. We have added an additional codelist for adding more different types of descriptions.

We have many description fields within RSR that provide a granular opportunity to explain the activities being undertaken. These sections help to provide a consistent public narrative for activities of an organisation and all publishers within RSR.

Additionally we are also including Project Updates within the description node. Where these are described, additional identifying information is also included as meta data.

[Codelist info](https://github.com/akvo/akvo-rsr/wiki/RSR-to-IATI-Codelist#description-fields)

### Participating Organisations <participating-org>
This node records any partner organisations working on the activity. In addition to the IATI identifying information, we have also added internal and partner identifiers to this node to provide some additional linking opportunities.

If the partner is providing funding for the project, then the total amount provided can also be included within this node. We aim to work with publishers to replace this field over time with the more granular information available within the transaction node.

[Codelist info](https://github.com/akvo/akvo-rsr/wiki/RSR-to-IATI-Codelist#participating-organisations)

### Other Identifier <other-identifier>
This node is used to pass through the project identifiers known by RSR and any other processing system in the data chain.

### Activity Status <activity-status>

### Activity Date <activity-date>

### Contact Information <contact-info>

### Activity Scope <activity-scope>

### Recipient Country <recipient-country>

### Recipient Region <recipient-region>

### Location <location>

### Sector <sector>

### Country Budget Items <country-budget-items>

### Policy Marker <policy-marker>

### Collaboration Type <collaboration-type>

### Default FLOW Type <default-flow-type>

### Default Finance Type <default-finance-type>

### Default Aid Type <default-aid-type>

### Default Tied Status <default-tied-status>

### Budget <budget>

### Planned Disbursement <planned-disbursement>

### Capital Spend <capital-spend>

### Transaction <transaction>

### Document Link <document-link>

### Related Activity <related-activity>

### Conditions <conditions>

### Results <result>
