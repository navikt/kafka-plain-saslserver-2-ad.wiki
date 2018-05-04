# Authentication

All classes under package `plain` are from kafka open source.
The focal point of authentication verification is placed in ```PlainSaslServer::evaluateResponse```.

The default SASL authentication is done by lookup into a JAAS config file containing all users of kafka (and passwords) on _**each**_ broker. That is replaced with the following simple logic
* Is user/password in cache, then ok, otherwise do LDAPS bind and add to cache if successful

```
...
        /* TTN Replaced by ldap proxy below
        val expectedPassword = jaasContext.configEntryOption(JAAS_USER_PREFIX + username,
                PlainLoginModule::class.java.name)
        if (password != expectedPassword) {
            throw SaslAuthenticationException("Authentication failed: Invalid username or password")
        }
        */


        //TTN ADDED
        log.debug("Authentication Start - $username")

        LDAPConfig.getByClasspath().let { ldapConfig ->

            // if not in cache, do ldap bind verification
            if (!(LDAPCache.alreadyBounded(ldapConfig.toUserDN(username), password) ||
                            LDAPCache.alreadyBounded(ldapConfig.toUserDNBasta(username), password)))

                LDAPAuthentication.init().use { ldap -> ldap.canUserAuthenticate(username, password) }
            else {
                log.debug("$username is cached")
                true
            }
        }.also { authenticated ->
            if (authenticated)
                log.debug("Authentication End - successful authentication of $username")
            else {
                log.error("Authentication End - authentication failed for $username")
                throw SaslAuthenticationException("Authentication failed! See LDAP bind exception in server log")
            }
        }
        //NTT
...
```
The following classes 


# Authorization