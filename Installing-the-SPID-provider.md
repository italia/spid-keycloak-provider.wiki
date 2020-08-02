## Prerequisites
In order to setup the SPID provider, you will need:

* A working installation of Keycloak version 12.0.0, compiled with a couple of not-yet-merged extra pull requests. You will have to build it yourself, but it's not hard!
* The compiled module of this Keycloak SPID Provider.

_TIP: If you can wait a bit, things are going to be easier once Keycloak 12.0.0 final is released._

## Build requirements
* git
* JDK8+
* Maven

## Build

### Keycloak 12.0.0 + patches
```
git clone https://github.com/keycloak/keycloak.git
cd keycloak
git fetch origin pull/7307/head pull/7294/head
git pull --no-commit origin pull/7307/head pull/7294/head
mvn -DskipTests -Pdistribution clean install
```

Please refer to the Keycloak documentation for build prerequisites and additional details.
At the end of the build process you will need to deploy the archive `./distribution/server-dist/target/KEYCLOAK-12.0.0-SNAPSHOT.zip` .

### The latest available version of this Keycloak SPID Provider

```
git clone https://github.com/lscorcia/keycloak-spid-provider.git
cd keycloak-spid-provider
git checkout keycloak-12
mvn clean package
```

This will generate the archive `./target/keycloak-spid-provider.jar`.

## Installation
This provider should be deployed as a module, i.e. copied under `{$KEYCLOAK_PATH}/standalone/deployments/`, 
with the right permissions. Keycloak will take care of loading the module, no restart needed.

I suggest using the install command in order to copy the archive with the correct user and group permissions:

```
sudo install -C -o keycloak -g keycloak target/spid-provider.jar /opt/keycloak/standalone/deployments/
```

Make sure the paths and user/group names are correct for your system.

Keycloak will automatically load the module in a couple of seconds. To verify that the module is loaded and
active, open the Keycloak admin console and access the "Identity Providers" section. Choose the 'Add provider' 
dropdown and you will find the "SPID" entry.

Once the module is ready, you can proceed to [[define the SPID IdPs|Defining-SPID-IdPs]].