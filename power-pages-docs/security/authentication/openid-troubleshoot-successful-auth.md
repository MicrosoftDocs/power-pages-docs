---
title: Troubleshoot OpenID Connect issues when sign-in fails after successful authentication in Power Pages
description: Learn how to resolve common OpenID Connect issues when sign-in fails after successful authentication in Power Pages.
author: shwetamurkute
ms.author: bipuldeora
ms.reviewer: smurkute
ms.date: 12/08/2026
ms.topic: troubleshooting-general
ms.custom: bap-template
ai-usage: ai-assisted
---

# Troubleshoot OpenID Connect issues when sign-in fails after successful authentication in Power Pages 

This article helps you resolve common OpenID Connect problems that occur when sign-in fails after successful authentication in Power Pages.

Authentication setting changes might take a few minutes to appear on your site. To apply changes immediately, [restart the site](../../admin/admin-overview.md).

For more detailed server-side error messages, use the [Power Pages DevTools extension](../../configure/devtools-addon.md).

## A 404 error appears after successful authentication

### Symptoms

You successfully authenticate at the identity provider, but the redirect back to Power Pages returns an HTTP 404 error.

### Cause

The HTTP method used by the identity provider doesn't match the configured OpenID Connect **Response mode**. The `form_post` response mode sends a POST request, while the `query` response mode sends a GET request.

### Resolution

1. Check the **Response type** and **Response mode** in the Power Pages identity provider configuration.
1. Configure the identity provider to use the response mode expected by Power Pages.
1. If **Response type** is `code`, set **Response mode** to `query`.
1. Verify that the redirect URI in the identity provider exactly matches the **Redirect URL** in Power Pages.

For supported response types and modes, see [Enter site settings in Power Pages](openid-provider.md#enter-site-settings-in-power-pages).

## An invalid sign-in attempt occurs after successful authentication

### Symptoms

After successful authentication at the identity provider, one of the following results occurs:

- Power Pages displays **Invalid sign-in attempt**.
- The user is redirected to the registration page.
- The user is prompted to redeem an invitation unexpectedly.

### Cause

Power Pages can't complete registration or associate the external identity with a contact. This behavior can occur when:

- The token issuer doesn't match the configured issuer.
- Registration is disabled or the site's open registration and invitation settings don't match the intended sign-in flow.
- The site requires an invitation, but the sign-in request doesn't include a valid invitation code.

### Resolution

1. Compare the `iss` claim in the ID token with **Issuer filter** and **Valid issuers** in the provider configuration.
1. If you manage authentication in the Power Pages design studio, verify that **External login** is on and that **Open registration** matches your intended sign-in flow. See [Select general authentication settings](configure-site.md#select-general-authentication-settings).
1. If you manage authentication in the Portal Management app, verify that the `Authentication/Registration/Enabled` and `Authentication/Registration/ExternalLoginEnabled` site settings are set to `true` if users are allowed to register by using the external provider.
1. If the site requires invitations, turn off **Open registration** in the design studio, or set `Authentication/Registration/OpenRegistrationEnabled` to `false` in the Portal Management app. Set the `Authentication/Registration/RequiresInvitation` [site setting](../../configure/configure-site-settings.md) to `true` and `Authentication/Registration/InvitationEnabled` to `true` in the Portal Management app, and have users start sign-in from a valid invitation link.
1. If the site doesn't require invitations, confirm that the site's registration settings match the intended user registration process. Don't enable open registration on a site that requires controlled access.
1. If the user should be associated with an existing contact, verify that the contact is active and that sign-in is enabled for it.

For more information, see [Set up site authentication](configure-site.md#select-general-authentication-settings) and [Authenticate and register](set-authentication-identity.md#authenticate-and-register).

## The email field is required or an external identity isn't created

### Symptoms

After successful authentication, Power Pages displays **The Email field is required**, doesn't create the external identity, or doesn't associate the user with the expected contact.

### Cause

Power Pages can't resolve the user's email address from the external identity. The identity provider might not return an email claim, or the configured `EmailClaimIdentifier` might not match the returned claim or UserInfo field.

If the authentication middleware already supplies an email address, Power Pages uses it first. Otherwise, Power Pages uses the claim specified by `EmailClaimIdentifier`. If the setting isn't configured or the specified claim or UserInfo field isn't found, Power Pages checks the standard email-address claim, `email`, `emails`, and `upn`, in that order.

### Resolution

1. Verify that the identity provider returns the user's email address in an `email`, `emails`, or `upn` claim, or in a custom claim.
1. If the provider uses a custom claim, create or correct the `Authentication/OpenIdConnect/{ProviderName}/EmailClaimIdentifier` [site setting](../../configure/configure-site-settings.md). Use the internal provider name from an existing site setting, with the same capitalization, rather than the display name. Set the value to the claim name or claim type URI, not an email address. For example, set `Authentication/OpenIdConnect/OpenId_1/EmailClaimIdentifier` to `custom_email`.
1. Include the required scopes, such as `openid email profile`, in the provider's **Scope** setting.
1. If the identity provider returns the email address from the UserInfo endpoint instead of the ID token, set `Authentication/OpenIdConnect/{ProviderName}/UseUserInfoEndpointforClaims` to `true` and set `EmailClaimIdentifier` to the field name prefixed with `userinfo.`, such as `userinfo.custom_email`. Configure the UserInfo endpoint, and make sure the identity provider returns an access token that Power Pages can use to call it. For configuration and precedence details, see **Email claim identifier** in [Additional settings in Power Pages](openid-provider.md#additional-settings-in-power-pages).
1. If an existing contact should be matched by email, verify **Contact mapping with email** separately. `EmailClaimIdentifier` doesn't enable this option.
1. Sign in again and verify that the contact's primary email address and external identity are created or updated as expected.

For more information, see [Does Power Pages require a specific claim in an ID token?](openid-faqs.md#does-power-pages-require-a-specific-claim-in-an-id-token)

## The wrong contact is used or a username or email conflict occurs

### Symptoms

After successful authentication, one of the following results occurs:

- The user is associated with the wrong contact.
- Power Pages creates a new contact instead of using an existing contact.
- Power Pages displays **The username is already taken**, **The email is already taken**, or **A user with this sign-in information already exists**.

### Cause

The token identifier, issuer, email claim, existing contact, and external identity records don't form a unique association. Email-based contact mapping can also fail when the token email doesn't exactly match the contact's primary email address or when duplicate contact records use the same email or external identity.

### Resolution

1. Determine how the provider maps users:
   - If **Contact mapping with email** is on, verify that the resolved email address exactly matches the contact's primary email address (`emailaddress1`). If `EmailClaimIdentifier` is configured, verify that it identifies the intended claim or UserInfo field.
   - If **Contact mapping with email** is off, verify that the token's stable user identifier, such as `sub` or `oid`, and its issuer match the existing external identity.
2. In Dataverse, search active and inactive contacts for duplicate primary email addresses, usernames, or external identities.
3. Correct the contact or external identity association so that only the intended contact uses the identifier and issuer.
4. Verify that the intended contact is active and has sign-in enabled.
5. Keep **Require unique email** on unless your business requirements allow multiple contacts to share an email address.

> [!IMPORTANT]
> Use email-based contact mapping only during a migration from another identity provider when existing contact records must be matched by email. Email addresses can change or be reassigned and shouldn't be treated as permanent identity identifiers. After migration, turn off email-based contact mapping and use a stable user identifier.

For more information, see [Manage external accounts](set-authentication-identity.md#manage-external-accounts) and [Power Pages security best practices](../security-best-practices.md#identity-and-authentication).

## Claims don't populate the contact record

### Symptoms

The user can sign in, but values from the ID token or UserInfo endpoint don't populate the expected columns on the contact record.

### Cause

The registration or login claims mapping is malformed, the target contact column doesn't exist or has an unsupported type, the claim isn't returned by the identity provider, or the configured claim name doesn't match the claim in the token.

### Resolution

1. Verify that each mapping uses the format `contact_column=token_claim`. Separate multiple mappings with commas. For example, use `firstname=given_name,lastname=family_name`.
1. Verify that the value on the left side is the logical name of an existing text or boolean column on the contact table and that its type matches the claim value.
1. Verify that the claim on the right side is present in the ID token or UserInfo response.
1. For UserInfo claims, create the `Authentication/OpenIdConnect/{ProviderName}/UseUserInfoEndpointforClaims` site setting, set it to `true`, and use the `userinfo.claimName` format.
1. If a standard claim isn't found by its short name, use its full schema URI. For example:
   - Use `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn` for `upn`.
   - Use `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname` for `given_name`.
   - Use `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname` for `family_name`.
1. Use **Registration claims mapping** to populate values when a contact is created and **Login claims mapping** to update values when a user signs in.

For more information, see [Additional settings in Power Pages](openid-provider.md#additional-settings-in-power-pages).

## The user remains signed in to the identity provider after signing out

### Symptoms

The user signs out of Power Pages but remains signed in to the OpenID Connect identity provider. When the user returns to the site, the identity provider might sign them in again without prompting for credentials.

### Cause

Federated sign-out or relying party (RP)-initiated logout isn't enabled, the provider's metadata doesn't include a valid `end_session_endpoint`, or the post-logout redirect URL isn't registered with the identity provider.

### Resolution

1. Edit the OpenID Connect provider in Power Pages and turn on **External logout**.
1. Turn on **RP initiated logout**.
1. Verify that the provider's metadata document includes a valid `end_session_endpoint`.
1. Configure **Post logout redirect URL** in Power Pages and register the same URL with the identity provider.
1. Save the provider configuration and restart the site.

For more information, see [Enter site settings in Power Pages](openid-provider.md#enter-site-settings-in-power-pages) and [FAQs about using OpenID Connect in Power Pages](openid-faqs.md).
