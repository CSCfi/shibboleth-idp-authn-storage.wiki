**Current File(s)**: conf/authn/storage-authn-config.xml, conf/authn/mfa-authn-config.xml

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

## Appyling storage authentication in Shibboleth Multi Factor Authentication.
Multi Factor Authentication is configured to file _mfa-authn-config-example.xml_. The provided file _conf/authn/mfa-authn-config-example.xml_ contains following simplified snippet. 

    <util:map id="shibboleth.authn.MFA.TransitionMap">

        <entry key="">
            <bean parent="shibboleth.authn.MFA.Transition" p:nextFlow="authn/IPAddress" />
        </entry>

        <entry key="authn/IPAddress">
            <bean parent="shibboleth.authn.MFA.Transition" p:nextFlow="authn/storage" />
        </entry>

        <entry key="authn/storage">
            <bean parent="shibboleth.authn.MFA.Transition">
                <property name="nextFlowStrategyMap">
                    <map>
                        <!-- If we do not have a storage event we perform password -->
                        <entry key="ReselectFlow" value="authn/Password" />
                    </map>
                </property>
            </bean>
        </entry>

        <entry key="authn/Password">
            <bean parent="shibboleth.authn.MFA.Transition" p:nextFlow="authn/store" />
        </entry>

        <!-- An implicit final rule will return whatever the final flow returns. -->
    </util:map>

The example mfa authentication performs first IPAddress authentication. If storage authentication is able to locate a satisfactory result for the user (username provided by IPAddress) that result is set as authentication result. If no result is found, Password authentication flow is executed. If Password authentication result is success, the result is saved to storage for next login.
