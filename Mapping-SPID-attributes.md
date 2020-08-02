This is the most tedious task. It is easy but repetitive and any error can go unnoticed for a long time,
so be careful when following the next steps.

The idea is that we have to tell Keycloak how to store the SPID attributes in its local user representation.
There is no one-size-fits-all way to do that, but I'll share the way I do it. Feel free to change this
strategy to fit your needs - just be consistent and look out for typos.

For each Identity Provider, click on the `Edit` button and go to the `Mappers` tab. We'll have to create
a new Mapper for each attribute we want to import.

## UserName Attribute
We'll start with the `UserName` attribute. Click on the `Create` button and set the following attributes:

| Name     | Mapper Type                     | Template                  |
|----------|---------------------------------|---------------------------|
| UserName | SPID Username Template Importer | ${ATTRIBUTE.fiscalNumber} |

This setup means that all SPID users will have their username set to their `fiscalNumber` SAML assertion 
value, lowercased according to the Keycloak convention (e.g. `tinit-jpqvqn30s18x699c`).

## Basic attributes
First Name, Last Name and Email address are essential to identify the user and need to be mapped to special
Keycloak attributes. Use the following table as a reference for the three mappers needed:

| Name      | Mapper Type             | Attribute Name | User Attribute Name |
|-----------|-------------------------|----------------|---------------------|
| FirstName | SPID Attribute Importer | name           | firstName           |
| LastName  | SPID Attribute Importer | familyName     | lastName            |
| Email     | SPID Attribute Importer | email          | email               |

## Other attributes
TODO