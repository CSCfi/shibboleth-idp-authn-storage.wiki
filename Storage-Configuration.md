**Current File(s)**: conf/idp-storageauthn.properties

## Storage Configuration
The storage configuration is in dp-storageauthn.properties.

* idp.storageauthn.salt: Salt used in hashing user to reference key. Replace it.
* idp.storageauthn.authenticationevent.lifetime: Maximum lifetime of user authentication references/events. Defaults to 1 week.
* iidp.storageauthn.reference.StorageService: Reference storage. Must be client-side. Defaults to shibboleth.ClientPersistentStorageService.
* idp.storageauthn.salt: salt used in hashing user to reference key
