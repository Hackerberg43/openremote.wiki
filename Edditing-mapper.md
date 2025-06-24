# Mapper Customization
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