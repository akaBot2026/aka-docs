---
title: "Approval signature"
description: "Users need a personal signature to sign when approving requests."
id: set-signature
sidebar_label: Approval signature
sidebar_position: 2
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Approval signature

Users need a personal signature to sign when approving requests.

**When to use:**

- An approver doesn't have a signature yet, but the request type requires one.
- An approver wants to save a signature before approving.

Save a hand-drawn signature or an image in your profile.

## Steps

1. Click the user card (1) at the bottom of the sidebar → **Personal Profile**.

   ![Personal Profile page: (1) user card at the bottom of the sidebar, (2) Signature tab next to Notifications and Preferences](/static/img/set-signature-open-payment-module.webp)

2. Select the **Signature** tab (2) ("This image is used when you approve").

3. Click **Draw signature** (3), sign in the box with your mouse, trackpad, or finger (**Clear drawing** to start over), then click **Use this signature**; or click **Upload signature** (**Change image** if one is already set) to select a PNG, JPEG, or WEBP image up to 256 KB; click **Remove signature** to delete it.

   ![Signature card when no signature is set: (3) Draw signature button, with Upload signature beside it; the message "No signing password set."](/static/img/set-signature-draw.webp)

4. If you don't have a signing password, the **Signing password** dialog opens automatically after you save your signature; enter a password of at least 6 characters and confirm it. To change it later, click the key icon in the corner of the card (the **Change signing password** dialog also asks for your current password). The page displays "Signing password set." when one is configured.

## Result

**Signature set up** — Your personal profile has a signature image and signing password, which are required for approval steps that require a signature.

**Check:** In Personal Profile → the "Signature" tab, confirm that the signature image is visible and the message "Signing password has been set." appears.

This is required only when the request type or approval step has "Require approval signature" enabled. If either item is missing, you cannot approve the request (see [Approval action rules](../approvals/overview.md#approval-action-rules)).

## Troubleshooting

- "Signature image is too large." or "Use a PNG, JPEG, or WEBP image.": select another image. "Current signing password is incorrect.": try again; if you forgot your password, ask an administrator to **Reset signing password** in **Administration** → **Users**.
