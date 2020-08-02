This is the most tedious task. It is easy but repetitive and any error can go unnoticed for a long time,
so be careful when following the next steps.

The idea is that we have to tell Keycloak how to store the SPID attributes in its local user representation.
There is no one-size-fits-all way to do that, but I'll share the way I do it. Feel free to change this
strategy to fit your needs - just be consistent and look out for typos.

For each Identity Provider, click on the `Edit` button and go to the `Mappers` tab. We'll have to create
a new Mapper for each attribute we want to import.

We'll start with the UserName attribute.

TODO