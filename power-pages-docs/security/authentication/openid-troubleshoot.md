---
title: Troubleshoot OpenID Connect issues when sign-in fails in the start before authentication
description: Learn how to resolve common OpenID issues in Power Pages when sign-in fails in the start before authentication.
author: shwetamurkute
ms.author: bipuldeora
ms.reviewer: smurkute
ms.date: 10/22/2026
ms.topic: troubleshooting-general
ms.custom: bap-template
ai-usage: ai-assisted
---

# Troubleshoot OpenID Connect issues when sign-in fails in the start before authentication

This article helps you resolve common OpenID Connect problems that occur when sign-in fails in the start before authentication.

Authentication setting changes might take a few minutes to appear on your site. To apply changes immediately, [restart the site](../../admin/admin-overview.md).

For more detailed server-side error messages, use the [Power Pages DevTools extension](../../configure/devtools-addon.md).

## The identity provider is missing or a 401 error appears

### Symptoms

The OpenID Connect provider doesn't appear on the sign-in page, or a 401 error appears when an external sign-in URL is opened directly.

### Cause

External account sign-in is disabled for the site.

### Resolution

If you manage authentication in the Power Pages design studio, turn on **External login** as described in [Select general authentication settings](configure-site.md#select-general-authentication-settings).

If you manage the setting in the Portal Management app, verify that the `Authentication/Registration/ExternalLoginEnabled` site setting is set to `true`. For more information, see [Local authentication, registration, and other settings](set-authentication-identity.md#enable-aspnet-identity-authentication).

## An error appears after you select the identity provider

### Symptoms

After you select the OpenID Connect identity provider on the sign-in page, an HTTP 404, 500, or 503 error appears. The browser might remain on a Power Pages URL that contains `ExternalLogin`.

### Cause

Power Pages can't construct the authorization request or retrieve the information it needs from the identity provider. One or more of the following provider settings might be incorrect or inaccessible:

- **Authority**
- **Metadata address**
- The `jwks_uri` endpoint in the OpenID Connect metadata document
- **Client ID**
- **Redirect URL**

### Resolution

1. Compare the **Authority**, **Client ID**, **Metadata address**, and **Redirect URL** values in Power Pages with the identity provider's application registration.
1. Open the metadata address in a browser and verify that it returns a valid OpenID Connect metadata document.
1. Find the `jwks_uri` value in the metadata document and verify that the endpoint is publicly accessible. Power Pages uses the keys at this endpoint to validate ID token signatures.
1. If the metadata or JWKS endpoint restricts access by network or IP address, allow Power Pages to access it.
1. If the site's domain or base URL changed, update the redirect URI in both Power Pages and the identity provider. The values must match exactly.

For more information, see [Set up an OpenID Connect provider](openid-provider.md).
