**Current File(s)**: conf/authn/storage-authn-config.xml

## Introduction
This page contains configuration principles on how to limit the use of existing Storage authentication results.

## Default limits.
The default reuse limits are defined in file _storage-authn-config.xml_. It contains a bean _AuthenticationEventLimits_ that has following properties to be set:
* authenticationMaxAge: Maximum time since the original authentication result was produced. If not defined anything goes. 
* lastAppliedMaxAge: Maximum time since the stored result was applied successfully. If not defined anything goes. 
* appliedTimesMax: Maximum times for stored result may have been applied before. If not defined anything goes. 

    `<bean id="AuthenticationEventLimits" parent="RPLimits" p:authenticationMaxAge="PT48H" p:lastAppliedMaxAge="PT8H" p:appliedTimesMax="10" />`

Interpreted as "The stored event may not be used more than ten times, it may not be used if has not been applied within 8 hours and it may not be used after total of 48 hours.

## Relying party limits
Reuse limits may also be defined per relying party. Those are listed in _RelyingPartyLimits_ - list. 

    <util:list id="RelyingPartyLimits">
        <bean id="example" parent="RPLimits" p:relyingPartyId="https://example.com" p:appliedTimesMax="5" /> 
    </util:list>
 
The example configuration limits reuse of result to 5 times for relying party _https://example.com_ without other restrictions.