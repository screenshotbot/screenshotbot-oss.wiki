
# Introduction

A default installation of Screenshotbot comes with a simple email/password based authentication and registration system. Screenshotbot does not intend to be full-fledged identity management platform, so this system is intentionally minimalist.

For more complex set ups, we suggest using [Keycloak](www.keycloak.org) as an Identity Management solution. Keycloak can connect to various different providers, with various different protocols (SAML, OpenID, LDAP etc.). Screenshotbot will authenticate with Keycloak via OpenID Connect.

As an example, if you wish to connect Screenshotbot with Google's SSO, you probably want to limit logins to your company domain. Screenshotbot's OpenID Connect implementation does not support this, but you can easily configure this in Keycloak with a few clicks. From Screenshotbot's perspective Keycloak provides a transparent "identifier" for the user.

In this document, we'll describe connecting to a Keycloak Identity Provider (IdP), but most of these instructions will work with another other IdP that supports OpenID Connect.

# Obtaining a client secret

Let's assume you're running screenshotbot at `https://screenshotbot.example.com`. Let's assume Keycloak is running at `https://keycloak.example.com`. Create a new realm called `screenshotbot`.

First you need to create your Client. On Keycloak, you can go to the *Clients* menu, and click *Create*. Give yourselft a *Client ID*, say `screenshotbot-example`, we'll use this name later in the configuration. Make sure your client protocol is `openid connect` and set your Access Type to `confidential`. Set the root URL to `https://screenshotbot.example.com`. For valid redirect URIs add `/account/oauth-callback` and `/account/oauth-signout-callback`.

Once you save this, a new *Credentials* tab will show up on the top. Let's click it, and copy your secret. So now you have a *Client ID* and a *Client Secret*. We can move on to the next step.

# Updating the config

We need to update [config.lisp](https://github.com/screenshotbot/screenshotbot-oss/wiki/Updating-config.lisp), to set up our new authentication provider.

```lisp
(setf (installation)
      (make-instance 'installation
                     :default-oidc-provider (make-instance 'oidc-provider
                                             :client-id "<from before>"
                                             :client-secret "<from before>"
                                             :identifier 'keycloak ;; use any name, but don't change it. the single quote is not a typo
                                             :scope "openid email profile"
                                             :issuer "https://keycloak.example.com/auth/realms/screenshotbot")))
```

At this point you can restart your server, and you will be redirected to keycloak to sign in.

# Configuring Profile pictures for GitHub as SSO

We rely on the the `userinfo` endpoint of the IdP providing a `picture` argument for profile picture. If you're using Keycloak with GitHub as an IdP, then you should map "avatar_url" to "profile" as an attribute. 
