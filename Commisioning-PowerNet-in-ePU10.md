### Prepare the powernet cloud to accept a new machine connection
1. Create a gateway in the cloud
2. Edit the gateway.
3. Click "Add Attribute". Select "custom attribute" set name to: "serialNumber" (case-sensitive) and value type to "text".
4. Set the serialNumber attribute to the machine serialnumber
5. Copy the clientId and clientSecret attributes from the gateway asset

6. Go to vdlpowernet.com/auth
7. In the relevant realm, go to clients and find the client with "clientId"
    * Enable "Client Authentication" and "Standard Flow"
    * Add Valid redirect URI: https://10.4.0.41/*
    * Add client scope "serialNumberScope" and "cloudRolesScope" as default


### Balenacloud
1. env vars .....