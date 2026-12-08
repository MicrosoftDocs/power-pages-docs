---
title: FAQs about using OpenID Connect in Power Pages
description: Get answers to frequently asked questions about using OpenID Connect providers for authentication on sites you create with Microsoft Power Pages.
ms.date: 12/07/2026
ms.topic: faq
ai-usage: ai-assisted
author: shwetamurkute
ms.author: bipuldeora
ms.reviewer: smurkute
contributors:
    - sandhangitmsft
    - dileepsinghmicrosoft
    - shwetamurkute
ms.custom:
  - bap-template
  - sfi-ropc-nochange
---

# FAQs about using OpenID Connect in Power Pages

This article provides information about common Power Pages scenarios and answers to frequently asked questions about using an authentication provider that conforms to the [OpenID Connect specification](https://openid.net/specs/openid-connect-core-1_0.html).

## Can you set up the built-in Entra ID provider as a separate OpenID provider?

No, you can't set up the default Entra ID provider as a separate OpenID provider.

## Do I need an OpenID Connect autodiscovery document to integrate with Power Pages?

An autodiscovery document, or OpenID Connect metadata document (also known as `/.well-known/openid-configuration`) is required to integrate with Power Pages. Power Pages uses the information in this document to create authorization requests and validate the authentication tokens.

If your identity provider doesn't provide an autodiscovery document, you can create one yourself and host it at any public location, including your website.

> [!NOTE]
> Similar to the discovery document, Power Pages also requires the identity provider to provide a public *JWKS URI* endpoint where the public keys are available to verify the signature of the ID token. This endpoint needs to be specified in the discovery document as the *jwks_uri* key.

## Does Power Pages support custom scope parameters in authentication requests?

Custom scope parameters can be specified using the **Scope** setting in your provider configuration.

## Does Power Pages support PKCE?

Yes. Power Pages supports Proof Key for Code Exchange (PKCE) with the `S256` code challenge method for the authorization code flow only. Set **Response type** to `code`, **Response mode** to `query`, and the `Authentication/OpenIdConnect/{ProviderName}/PKCEEnabled` site setting to `true`. PKCE is disabled by default and isn't supported for implicit or hybrid flows.

Power Pages stores the code verifier in a temporary `.AspNet.PKCE.{ProviderName}` cookie. The cookie must remain available until the token exchange; otherwise, authentication fails. Its default lifetime is 600 seconds (10 minutes). Learn how to [configure PKCE and its cookie settings](openid-provider.md#configure-pkce).

## Why is the username in a contact or external identity record in Dataverse different from what the user entered on the sign-in page?

The username field in a contact record and an external identity record shows the value that's sent in either the sub claim or object ID (OID) claim for Microsoft Entra&ndash;based providers. This is because the sub claim represents the user identifier and is guaranteed by the identity provider to be unique.

## Why isn't a user signed in as the expected existing contact?

How the site matches an existing contact depends on the **Contact mapping with email** (`AllowContactMappingWithEmail`) setting:

- If `AllowContactMappingWithEmail` is on, the site matches the contact by **Primary Email Address** using the resolved email address. You can specify a custom email claim with the `EmailClaimIdentifier` site setting. Learn [how Power Pages determines the email claim](#does-power-pages-require-a-specific-claim-in-an-id-token).
- If `AllowContactMappingWithEmail` is off, the site matches the contact by **Username** using the user identifier claim (`sub` or `oid`).

Turn on `AllowContactMappingWithEmail` only during a migration from another identity provider when you need to match existing contact records by email. After migration, turn it off and use a stable user identifier because email addresses can change or be reassigned.

## Does Power Pages support signing out from OpenID Connect&ndash;based providers?

Power Pages authentication supports the front-channel sign-out technique to sign out from both the application and the OpenID Connect&ndash;based provider.

## Does Power Pages support single sign-out?

Power Pages doesn't support the single sign-out technique for OpenID Connect&ndash;based providers.

## Does Power Pages require a specific claim in an ID token?

Power Pages requires a claim that represents the user's email address. By default, Power Pages reads the following claims from the ID token, in this order, to set the contact's **Primary Email Address** in Dataverse:

1. `email`
2. `emails`
3. `upn`

If the [Email claim identifier](openid-provider.md#additional-settings-in-power-pages) site setting is configured, Power Pages uses the specified claim for the user's email address.

Power Pages also uses the resolved email address to search for an existing contact when **Contact mapping with email** is enabled. For fallback behavior, precedence rules, and UserInfo configuration, see **Email claim identifier** in [Additional settings in Power Pages](openid-provider.md#additional-settings-in-power-pages).

## Can I get access to tokens (ID or access) using JavaScript?

The ID token provided by the identity provider isn't available using JavaScript or any standard technique on the client side. It's used only for authentication. However, if you're using the implicit grant flow, you can use the methods provided by your identity provider to get access to ID or access tokens. For example, Microsoft Entra ID provides the [Microsoft Authentication Library](/azure/active-directory/develop/msal-overview) for this scenario.

## Can I use a custom OpenID Connect provider instead of Microsoft Entra ID?

Power Pages supports any identity provider that conforms to the standard [OpenID Connect specification](https://openid.net/specs/openid-connect-core-1_0.html).

### See also

- [Set up an OpenID Connect provider](openid-provider.md)
- [Troubleshoot OpenID Connect issues in Power Pages](openid-troubleshoot.md)
