---
title: "Signature verification"
description: "Recipients of PDF payment forms want to verify the form's digital signature."
id: signed-form
sidebar_label: Verify
sidebar_position: 1
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Signature verification

Recipients of PDF payment forms want to verify the form's digital signature.

**When to use:**

- Recipients of a PDF payment form want to know whether it has been altered.

Verification runs in the browser; the file is not uploaded to a server.

## Steps

1. In the sidebar, under **Support**, click **Verify signed document**; the page opens in a new tab and does not require sign-in (path `/verify`).
2. Drag and drop or **select a file** containing the PDF payment form downloaded from Autonomous Payment Agent - Payment module (PDF files only). The file never leaves your device; the browser only downloads Autonomous Payment Agent - Payment module's public root certificates for verification.
3. Wait for "Checking signature…". If a technical error occurs, the page displays "Could not verify the file. Please try again."
4. If the form is valid, the page displays "Valid form, unchanged" along with the following details: Payment form (Request ID, Document number, Document version, Creation date), Signature (Format, Signed at, Trusted timestamp, Hash, Algorithm), Signer certificate (with a "Self-signed" label for self-signed certificates, commonly used in test environments), and, when multiple certificates are present, Certificate chain.
5. Otherwise, the page displays "Could not verify" with one of the following reasons: the file has no digital signature; content was added to the file after signing; the file was modified after signing or the signature is corrupted; the signature is intact, but the signer certificate is not on Autonomous Payment Agent - Payment module's trusted list; the certificate was not valid at the time of signing.

## Troubleshooting

- You need a signed form to get a valid result: download the form from the details page of a submitted request using **Download signed form** (or **Export file** in the row under **My Requests**); forms for requests that have not been submitted are not signed.
