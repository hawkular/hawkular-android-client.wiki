The Hawkular Android application will be based on AeroGear components stack.

There are actually two key components which will be used: AeroGear Pipe, AeroGear Push and AeroGear Authz. The Pipe module will be used for REST communication, the Authz to authenticate in Keycloak and the Push module will provide push notifications support for Hawkular alerts.

There is nothing specific to say at moment about the architecture itself, it will be more clear when actual requirements for the application will be formed. The only thing I’ve already encountered is pipes creation. I would like to abstract the pipes creation process to some sort of a client class, which will combine all network-specific configuration, such as setting correct server paths and so on.

The project of course will use Gradle as build system, because it is the current Google-supported one. I’ll probably utilize dependency injection as well for resource providing, such as the client described above.