### API Documentation
An API or Application Programming Interface is a way for machines to read and write information to each other through a series of established protocols and tools. We have implemented an API within RSR that allows access to authenticated users to be able to collect or send their information automatically.

There are many different opportunities to explore when utilising the API. We have written a [blog post](http://akvo.org/blog/how-to-use-the-akvo-rsr-api/) to further describe these options.

A REST API is available at [http://rsr.akvo.org/rest/v1/](http://rsr.akvo.org/rest/v1/) built using [Django REST Framework](http://www.django-rest-framework.org).

All use of the API needs to conform to our [API Code of Conduct](http://akvo.org/help/api-code-of-conduct/).

APIs provide a simple and effective way to communicate between systems in a loosely coupled structure. This means that data can be passed from one place to another in a standardised format and structure so that this data can be utlised at the receiving end.

We believe that APIs are the foundation of inter-system communication for the web, and we are committed to providing end points for our partners to connect directly with RSR in the way that suits them.

About APIs | RSR Read API | RSR Write API
:---: | :---: | :---: 
[[/images/help.png]] | [[/images/chart.png]] | [[/images/database.png]]
[About RSR APIs](http://akvo.org/blog/how-to-use-the-akvo-rsr-api/) | [RSR Read API Documentation](https://github.com/akvo/akvo-rsr/wiki/RSR_Partner-API-Read) | [RSR Write API Documentation](https://github.com/akvo/akvo-rsr/wiki/RSR_Partner-API-Write)
Information about the RSR APIs and how they can be used. | How to collect information from RSR to visualise or publish in your own way. | How to deliver information to RSR for creation of projects or portfolio data.


## API Access

Read access to privileged data as well as write access require an API key.  
This key can be obtained from the [My Details](https://rsr.akvo.org/en/myrsr/details/) page in RSR.
It needs to be passed with an 'Authorization' header
as follows:

    Authorization: Token <API key>
