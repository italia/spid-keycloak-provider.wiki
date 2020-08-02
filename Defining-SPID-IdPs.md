Keycloak is running and the SPID provider is loaded. Now, download all the latest SPID IdPs 
metadata documents at https://registry.spid.gov.it/identity-providers and create a new SPID Identity Provider
for each one of them. 

* In the `Identity Providers` configuration, click on `Add provider`, then `SPID`;
* In the `Add Identity Provider` page, scroll to the bottom and `Import from file` the provider metadata 
downloaded above. Click on the `Import` button;
* Most of the fields will be filled in automatically - we'll now take care of the remaining ones;

### Main section
  * **Alias**: enter a name for the provider.  
    _TIP: since it will be used as an URL component, avoid spaces_;
  * **Trust Email**: set to `ON`;
  * **Sync Mode**: `Force`. This setting always updates the user data in Keycloak with the latest from the SPID IdP;
  * **Principal Type**: set to `Attribute [Name]`;
  * **Principal Attribute**: appears when Principal Type is set. Set it to `fiscalNumber`;

### SAML Config section
  
