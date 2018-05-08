# Authentication

All classes under package `plain` are from kafka open source.
The focal point of authentication verification is placed in ```PlainSaslServer::evaluateResponse```.

The default SASL authentication is done by lookup into a JAAS config file containing all users of kafka (and passwords) on _**each**_ broker. That is replaced with the following simple logic
* Is user/password in cache, then ok, otherwise do LDAPS bind and add to cache if successful

```kotlin
...
        //TTN ADDED
        log.debug("Authentication Start - $username")

        LDAPConfig.getByClasspath()
                .let { ldapConfig ->
                    // if not in cache, do ldap bind verification
                    if (!(LDAPCache.userExists(ldapConfig.toUserDN(username), password) ||
                                    LDAPCache.userExists(ldapConfig.toUserDNBasta(username), password)))

                        LDAPAuthentication.init()
                                .use { ldap ->
                                    ldap.canUserAuthenticate(username, password)
                                            .also { authenResult ->
                                                if (authenResult.authenticated) {
                                                    LDAPCache.userAdd(authenResult.userDN, password)
                                                    log.info("Bind cache updated for ${authenResult.userDN}")
                                                }
                                                else
                                                    log.error("Cannot authenticate $username, please verify AD")
                                            }
                                }.authenticated
                    else {
                        log.debug("$username is cached")
                        true
                    }
                }
                .also { authenticated ->
                    if (authenticated)
                        log.debug("Authentication End - successful authentication of $username")
                    else {
                        log.error("Authentication End - authentication failed for $username")
                        throw SaslAuthenticationException("Authentication failed! Please verify $username in AD")
                    }
                }
        //NTT        
...
```
_**Observation**_, we have a self-service system called BASTA, automatic creation of service accounts. Those are placed one level down from all the other service accounts. That's the reason for lookup with two different distinguished name (DN).

The following classes, placed in package `ldap`, are used for authentication
* LDAPConfig - holding the ldapconfig.yaml configuration
* LDAPCache - containing a cache for bind and group membership
* LDAPBase - base class for LDAP connection
* LDAPAuthentication - based on LDAPBase, performing LDAP bind and eventually add to bind cache

# Authorization
Classes in package `authorization` is the essence of authorization, group membership of groups placed in topic ACLs. SimpleLDAPAuthorizer inherits from the default kafka open source SimpleAclAuthorizer. The focal point of authorization is SimpleLDAPauthorizer::authorize.

_**Observation**_, we are not handling security between core kafka components (zookeeper, broker, schema registry - see super.users in server.properties), that is the reason for calling super.authorize.

_**Observation**_, in order to keep authorization as simple as possible, the group mechanism is empty. See use of `--group *` when adding consumer ACL to topic in section [3. Test drive](https://github.com/navikt/KafkaPlainSaslServer2AD/wiki/3.-Test-drive)
```kotlin
        //TODO ResourceType.GROUP - under change in minor version - CAREFUL!
        // Warning! Assuming no group considerations, thus implicitly, always empty group access control lists
        if (resource?.resourceType()?.toJava() == ResourceType.GROUP) {
            log.debug("Authorization End - $principal trying $lOperation from $host on $lResource is authorized ($uuid)")
            return true
        }
``` 
In case of not authorized, the rest of the logic in our authorize will check for group membership. The class GroupAuthorizer checks group cache first, then eventually use of LDAPAuthorize.

Most of the classes in package `ldap` are already known, except
* JAASContext - extracting the user and password used by kafka broker (exists in LDAP). Most LDAP servers require a binding before other operations (search, compare, ...) are allowed. 
* LDAPAuthorize - based on LDAPBase, performing group membership verification and eventually add to group cache 