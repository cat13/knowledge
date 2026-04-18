  

https://vivihealth.atlassian.net/browse/VHEN-611

  

database upgrade

/upgrade postgis.

loging as postgres

select pts database

using pw of postgres

SELECT postgis_extensions_upgrade();

ALTER EXTENSION postgis UPDATE TO '3.2.5';

  

  

plan:

maybe this is what we looking for [firebase auth](https://firebase.google.com/docs/auth/web/custom-auth)

or

[https://firebase.google.com/docs/auth/web/saml](https://firebase.google.com/docs/auth/web/saml)

  

  

After reviewing the Lightning setup document, I found it more confusing. The document doesn't cover authorization, login, or Single Sign-On (SSO), so I'm unsure of its relevance to this ticket.