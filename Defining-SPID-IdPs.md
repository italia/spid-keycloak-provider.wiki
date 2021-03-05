Keycloak is running and the SPID provider is loaded. Now, download all the latest SPID IdPs 
metadata documents at https://registry.spid.gov.it/identity-providers and create a new SPID Identity Provider
for each one of them. 

* In the `Identity Providers` configuration, click on `Add provider`, then `SPID`;
* In the `Add Identity Provider` page, scroll to the bottom and `Import from file` the provider metadata 
downloaded above. Click on the `Import` button;
* Most of the fields will be filled in automatically - we'll now take care of the remaining ones.

### Main section
  * **Alias**: enter a name for the provider.  
    _TIP: since it will be used as an URL component, avoid entering space characters_;
  * **Trust Email**: set to `ON`;
  * **Sync Mode**: set to `Force`. This setting always updates the user data in Keycloak with the latest from the SPID IdP;

### SAML Config section
  * **Principal Type**: set to `Attribute [Name]`;
  * **Principal Attribute**: appears when `Principal Type` is set. Set it to `fiscalNumber`;
  * **SAML Signature Key Name**: set to `None`;
  * **Attribute Consuming Service Index**: set to `1`. This corresponds to the index of the Attribute Consuming Service defined in your SP metadata - if you have more than one, you can change it to the value you need.

The next attributes are used to automatically generate a SPID compliant SAML SP metadata document. If you plan on handcrafting your metadata document there is no need to fill them, but I strongly suggest to set them in order to have an automatically-built guideline for your customization. As the SPID SP metadata is actually the union of all of the metadata for the different IdPs, **you will only need to set those in the first SPID IdP in alphabetical order**. The values for all the other providers will be ignored, so just let them blank.

  * **Attribute Consuming Service Names**: Comma separated list of localized service names. Each string should be entered in the format `<locale>|<text>`, i.e. `en|Online services,it|Servizi online`;
  * **Organization Names**, **Organization Display Names**, **Organization URLs**: Localized data for the organization, same format as above;
  * **Private SP**: set to `ON` if your organization is a private entity, `OFF` if it is a Public Administration;
  * **IPA Code** (Public SP only): Enter the IPA Code of the Public Administration;
  * **VAT Number**, **Fiscal Code** (Private SP only): Enter the VAT Number and the Fiscal Code of the private entity;
  * **Company Name (Other)**, **Phone (Other)**, **Email (Other)**: Technical contact info for the organization;
  * **Company Name (Billing)**, **Phone (Billing)**, **Email (Billing)** (Private SP only): Billing contact info for the organization.

### Requested AuthnContext Constraints section
Here you can specify which SPID Level you want to request to the IdP:

  * **Comparison**: set to `Minimum` or `Exact` depending on your needs;
  * **AuthnContext ClassRefs**: enter - in order from the most preferred to the least preferred - one or more of the SPID Authentication Level classes. Valid values are:  
    * `https://www.spid.gov.it/SpidL3`
    * `https://www.spid.gov.it/SpidL2`
    * `https://www.spid.gov.it/SpidL1`

    _TIP: Remember to click the `+` symbol after adding an element, otherwise it won't be saved!_

Repeat the operations above for each of the SPID IdPs. Now we are ready to [[compile our Service Provider metadata|Generating-SP-metadata]].