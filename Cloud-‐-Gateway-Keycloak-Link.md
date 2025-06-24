Some notes on achieving this manually:
## On the cloud:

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