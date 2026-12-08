---
title: Troubleshoot OpenID Connect issues when authentication fails at the identity provider in Power Pages
description: Learn how to resolve common OpenID Connect issues when authentication fails at the identity provider in Power Pages.
author: shwetamurkute
ms.author: bipuldeora
ms.reviewer: smurkute
ms.date: 12/08/2026
ms.topic: troubleshooting-general
ms.custom: bap-template
ai-usage: ai-assisted
---

# Troubleshoot OpenID Connect issues when authentication fails at the identity provider in Power Pages

This article helps you resolve common OpenID Connect problems that occur when authentication fails at the identity provider in Power Pages.

Authentication setting changes might take a few minutes to appear on your site. To apply changes immediately, [restart the site](../../admin/admin-overview.md).

For more detailed server-side error messages, use the [Power Pages DevTools extension](../../configure/devtools-addon.md).

## The identity provider displays an authentication error

### Symptoms

After Power Pages redirects the user, the identity provider displays an error and doesn't return the user to the site. For example, Microsoft Entra ID might display an `AADSTS` error, or Azure AD B2C might display an `AADB2C` error.

### Cause

The identity provider rejected the authentication request. Common causes include an unregistered redirect URI, an incorrect client ID, missing consent, an invalid user flow or policy, or a user who isn't allowed to access the application.

### Resolution

1. Record the error code and correlation or trace ID displayed by the identity provider.
1. Verify the client ID, redirect URI, user flow or policy, scopes, and consent in the identity provider's application registration.
1. Verify that the user is allowed to access the application and complete the selected sign-in flow.
1. Use the error code to identify the configuration problem. See [Microsoft Entra authentication and authorization error codes](/entra/identity-platform/reference-error-codes) or [Azure AD B2C error codes](/azure/active-directory-b2c/error-codes).
