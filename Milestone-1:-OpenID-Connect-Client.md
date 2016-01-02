Milestone 1 will add an OpenID Connect client for Django Admin Sign-In to create the initial HIE of One droplet. 

Testing of Milestone 1 will be to enable an Admin to add Google Sign In as the first registered OpenID provider using the Django Admin interface. 

Milestone 1 code must execute without breaking the FreedomBox environment as saved at the end of Milestone 0. Integration with Plinth or any other FreedomBox components is at the option of the developer. Milestone 1 code will be pulled into this repository and clear installation instructions onto the MyAS droplet must be provided.

Subsequent milestones will add Dynamic OP registration (e.g. with MITREid Connect), Let’s Encrypt SSL certificates, and UMA AS functionality including HTML forms for resource registration and dynamic client registration. Testing of subsequent milestones will be against related open source OAuth and UMA projects.

***
**Tools**
* Django Googleauth https://pypi.python.org/pypi/django-googleauth/2.0 
* Google Identity Platform https://developers.google.com/identity/protocols/OpenIDConnect 
* OAuth 2.0 Resource Set Registration https://docs.kantarainitiative.org/uma/draft-oauth-resource-reg.html
* OAuth 2.0 Dynamic Client Registration https://tools.ietf.org/html/draft-ietf-oauth-dyn-reg-30
