**Current File(s)**: conf/authn/storage-authn-config.xml, conf/authn/mfa-authn-config.xml, conf/authn/general-authn.xml

## Introduction
This page contains configuration examples for a naive MFA case of combining IPAddress and Password authentication and using Storage authentication to store the result of Password authentication for the coming times.

## Configuring authentication flows to use by storage authentication.
The storage authentication is configured to identify 1) flow producing authentication result containing the subject we look stored result for (or save it) and 2) flow that produces the actual result we want to save. The input flows are defined in file _storage-authn-config.xml_.  The example snippet 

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

has a example of defining the _IPAddress_ as the flow producing the username and _Password_ as the flow of which result we want to use as storage authentication result. You may define multiple flows for each purpose in which case the first flow in the list that is able to produce the result is used.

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

## Declaring storage authentication flows
For MFA flow to use storage authentication flows they need to be declared as available flows in general-auth.xml. Note that the storage authentication flow should match for it's definition the flow it presents the stored result for. The following example is for the Password case we have followed.

    <bean id="authn/storage" parent="shibboleth.AuthenticationFlow"
                p:passiveAuthenticationSupported="true"
                p:forcedAuthenticationSupported="true" >
        <property name="supportedPrincipals">
            <list>
              <bean parent="shibboleth.SAML2AuthnContextClassRef"
                  c:classRef="urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport" />
              <bean parent="shibboleth.SAML2AuthnContextClassRef"
                  c:classRef="urn:oasis:names:tc:SAML:2.0:ac:classes:Password" />
              <bean parent="shibboleth.SAML1AuthenticationMethod"
                  c:method="urn:oasis:names:tc:SAML:1.0:am:password" />
            </list>
          </property>
        </bean> 

**Note!** forcedAuthentication case is not documented yet. 

We need to define also the flow that stores the result. It never produces the result so the supported principals is irrelevant.

    <bean id="authn/store" parent="shibboleth.AuthenticationFlow"
                p:passiveAuthenticationSupported="true"
                p:forcedAuthenticationSupported="true" />
