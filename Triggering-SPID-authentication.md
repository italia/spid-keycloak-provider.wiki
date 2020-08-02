Triggering a SPID authentication works just like any other IdP login: remote IdPs show up in the Keycloak login screen as buttons on the right side.  Now, you can't test authentication with real SPID IdPs before your SP metadata is accepted and distributed by the central federation, but there are a couple of test tools you can use to verify your implementation.

## The online SPID Test IdP
You can register an additional IdP in your keycloak setup for the online SPID Test Provider. The IdP metadata document is available at https://idptest.spid.gov.it/metadata and you must register your SP metadata at https://idptest.spid.gov.it/admin/databasesprecord/ before attempting a login. You can find valid credentials and the expected attribute values at https://idptest.spid.gov.it/users.

_TIP: The online SPID Test IdP has some kind of funky cache for SP metadata - check twice your document is correct before submitting it. In my tests, every time I had to update the SP metadata I had to delete it from the repository and wait 24 hours, otherwise the new one would not be picked up._

After your tests are over you can just set to `Off` the `Hidden` property in the Identity Provider configuration and it won't be available for login anymore.

## The local SPID TestEnv docker environment
If you need to do a lot of tests, it can be easier to setup the SPID TestEnv docker environment (https://github.com/italia/spid-testenv2/). As the name says, it's a Docker environment very similar to the online SPID Test IdP. Some of the checks are different though, so I would recommend testing with both. You will need 