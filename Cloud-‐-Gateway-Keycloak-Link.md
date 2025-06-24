Some notes on achieving this manually:
# Manual setup (not necessary for vdl-es deployment)
On the cloud:

Create Client scope to pass the serialNumber user attribute
1. Create Client Scope with name "serialNumberScope"

![afbeelding](https://github.com/user-attachments/assets/76c98fab-8a2e-46ef-afec-781428c5a6ee)


2. Add new mapper: 

![afbeelding](https://github.com/user-attachments/assets/beab8b88-9720-496e-9c7a-c095b4eba961)

Choose 'Configure a new mapper'
* Name: "serialNumberMapper"
* User Attribute: "serialNumber"
* Token Claim Name: "serialNumber"

![afbeelding](https://github.com/user-attachments/assets/b4368359-6209-4ba7-b817-52c0826964f6)

Create Client for a gateway:
* Step 1: Client ID: "gateway-XYZ"
* Step 2: Enable "Client Authentication"
* Step 3: Enable "standard flow"  ?????????
* Step 4: Add Valid redirect URI: https://hostname/*
* Add client scope "serialNumberScope" and "cloudRoleScope" as default


Create Identity provider:

* Select Keycloak-oidc
* Discovery endpoint, fill in the correct realm in the url instead of 'REALMNAME': https://hostname/auth/realms/REALMNAME/.well-known/openid-configuration
* Client ID: "gateway-XYZ", credentials found on the cloud instance gateway client
* Save it and edit
* Enable "Verify essential claim"
* Essential claim: "serialNumber"
* Essential claim value: The serial number of this gateway instance




# Auto Setup (VDL Custom Project)
## Mapper Customization
The configuration for which roles in the cloud IDP result in which roles in the gateway, are configured in:
Identity Providers --> [keycloak-oidc] --> Mappers

This configuration is done in the setup script:
_setup/src/main/java/org/openremote/manager/setup/vdl/VdlKeycloakGatewaySetup.java_

`Line: 157:        // Add mappers to the identity provider for mapping cloud roles to gateway roles`

Intitially, a 1 on 1 mapping was setup:

        // Add mappers to the identity provider for mapping cloud roles to gateway roles
        ClientRole.ALL_ROLES.forEach(role -> {
            String mapperName = role.replaceAll(":", " ");

            Map<String, String> mapperConfig = new HashMap<>();
            mapperConfig.put("syncMode", "FORCE");
            mapperConfig.put("claim", "cloudRoles");
            mapperConfig.put("claim.value", role);
            mapperConfig.put("role", "openremote." + role);

            keycloakProvider.createUpdateIdentityProviderMapper(IDP_REALM, IDP_ALIAS, mapperName, "oidc-role-idp-mapper", mapperConfig);
        });

This can be changed into a more custom setup, such as one role in the cloud resulting in multiple roles in the gateway.