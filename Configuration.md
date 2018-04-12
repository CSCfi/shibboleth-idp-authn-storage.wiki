**Current File(s)**: opt/shibboleth-idp/conf/authn/storage-authn-config.xml, mfa-authn-config.xml

## Configuring authentication flows to use by storage authentication.
The storage authentication needs to be configured for authentication flows that produce the user key (username) to store and fetch results for and the actual flows that produce the result to be stored. The flows are defined in file _storage-authn-config.xml_.  The example snippet 

    <!-- List authentication flow(s) used to identify user. The username of the first listed flow able to provide it will 
        be used as the key -->
    <util:list id="StorageUsernameAuthenticationFlows">
        <ref bean="authn/IPAddress" />
    </util:list>

    <!-- List flow(s) of which result is stored as authentication event. The result of the first flow providing result is 
        stored only -->
    <util:list id="StorageAuthenticationEventAuthenticationFlows">
        <ref bean="authn/Password" />
    </util:list>

has a naive example of defining the _IPAddress_ as flow producing the username and _Password_ as the flow of which result we want to use as storage authentication result. You may define multiple flows for each purpose in which case the first flow in the list that is able to produce the result is used.

## Configuring storage authentication to mfa-authentication.
