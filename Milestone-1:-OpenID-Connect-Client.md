Milestone 1 will add an OpenID Connect client for Django Sign-In to create the initial HIE of One droplet. 

Testing of Milestone 1 will be to enable an Admin to add Google Sign In as the first registered OpenID provider using the Django Admin interface.

Update 1/19 - It might be that [allauth](http://www.intenct.nl/projects/django-allauth/)is better for this than  the libraries in the paragraph below. Thank you to the Upwork freelancer that made this suggestion!

Milestone 1 code must execute without breaking the FreedomBox environment as saved at the end of Milestone 0. I believe most of the needed code is [here](https://pypi.python.org/pypi/django-googleauth/2.1). I hope we can maintain the IS_STAFF distinction to separate full admins (the patient) from UMA Requesting Parties in future milestones. I also hope we can enhance the django-googleauth/2.1 code with a (sqlite?) table so that we can add other OpenID providers such as MITREid Connect in the future. The Plinth instructions are [here](https://wiki.debian.org/FreedomBox/Manual/Developer). Milestone 1 code will be pulled into this repository and clear installation instructions onto the MyAS droplet must be provided.

Subsequent milestones will add Dynamic OP registration (e.g. with MITREid Connect), and UMA AS functionality including HTML forms for resource registration and dynamic client registration. Testing of subsequent milestones will be against [NOSH](https://noshemr.wordpress.com/) and other open source OAuth and UMA projects.

***
**Tools**
* http://www.intenct.nl/projects/django-allauth/
* Django Googleauth https://pypi.python.org/pypi/django-googleauth/2.1 
* Google Identity Platform https://developers.google.com/identity/protocols/OpenIDConnect 
* OAuth 2.0 Resource Set Registration https://docs.kantarainitiative.org/uma/draft-oauth-resource-reg.html
* OAuth 2.0 Dynamic Client Registration https://tools.ietf.org/html/draft-ietf-oauth-dyn-reg-30
