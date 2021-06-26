
# Introduction

A default installation of Screenshotbot comes with a simple email/password based authentication and registration system. Screenshotbot does not intend to be full-fledged identity management platform, so this system is intentionally minimalist.

For more complex set ups, we suggest using [Keycloak](www.keycloak.org) as an Identity Management solution. Keycloak can connect to various different providers, with various different protocols (SAML, OpenID, LDAP etc.). Screenshotbot will authenticate with Keycloak via OpenID Connect.

As an example, if you wish to connect Screenshotbot with Google's SSO, you probably want to limit logins to your company domain. Screenshotbot's OpenID Connect implementation does not support this, but you can easily configure this in Keycloak with a few clicks. From Screenshotbot's perspective Keycloak provides a transparent "identifier" for the user.

In this document, we'll describe connecting to a Keycloak Identity Provider (IdP), but most of these instructions will work with another other IdP that supports OpenID Connect.


