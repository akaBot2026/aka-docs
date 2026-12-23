---
title: "Payment request form"
description: "Administrators design the PDF form of a request type: adding fields, adjusting text styles, expense tables, the logo, copying a form, and publishing."
id: payment-request-form
sidebar_label: Payment request form
sidebar_position: 4
displayed_sidebar: autonomousPaymentAgentSidebar
---

# Payment request form

The **Payment Request Form** tab decides what the printed request (PDF) of a request type looks like: the title, the logo, which information is printed, the expense table, and the signature boxes. This guide walks through the whole designer, from adding a field to publishing.

> Company names, fields, and amounts in the screenshots are sample data. The numbers in the orange circles on the screenshots match the numbers in parentheses in the text next to them.

## Contents

1. [Before you start](#1-before-you-start)
2. [Open the designer](#2-open-the-designer)
3. [Add a field to the form](#3-add-a-field-to-the-form)
4. [Adjust position and text style](#4-adjust-position-and-text-style)
5. [Fixed text and text with values](#5-fixed-text-and-text-with-values)
6. [Expense, beneficiary, and approval process tables](#6-expense-beneficiary-and-approval-process-tables)
7. [Logo and images](#7-logo-and-images)
8. [Copy the form from another type](#8-copy-the-form-from-another-type)
9. [Save and publish](#9-save-and-publish)
10. [The form after submission](#10-the-form-after-submission)
11. [Complete example](#11-complete-example-print-the-amount-in-words)
12. [Common errors](#12-common-errors)

---

## 1. Before you start

**Required role:** **Operations** or **Administrator**.

**Do first:**

- Finish the fields on the **Request Flow** tab and click **Save**. The form can only print fields that the request type has.
- Prepare the logo file and the organization name printed at the top of the page.
- Use a computer with a wide screen, which makes the designer easier to work with.

Every request type comes with a default form, so you only need to edit what is different.

**When do changes take effect?**

| Action        | Where            | Result                                                                                         |
| ------------- | ---------------- | ---------------------------------------------------------------------------------------------- |
| **Save form** | In the designer  | Saves to the draft immediately; you **do not need** to click Save on the page                  |
| **Publish**   | Top-right corner | Creates a new version. Only requests submitted from then on are printed with the new form      |

---

## 2. Open the designer

1. Go to **Configuration › Request Types** and click the pencil icon on the type you want to edit.
2. Select the **Payment Request Form** tab (1). The preview (3) appears, with sample values inside `<<…>>`.
3. Click **Edit form** (2).

![Payment Request Form tab: (1) selected tab, (2) Edit form button, (3) preview with sample values](/static/img/bieu-mau-de-nghi-thanh-toan-01-tab-bieu-mau.png)

The designer opens in full screen:

![Designer: (1) available fields, (2) buttons to add text, a table, or an image, (3) canvas, (4) Field list, (5) Copy from…, (6) Reset, (7) Save form, (8) Close](/static/img/bieu-mau-de-nghi-thanh-toan-02-trinh-thiet-ke.png)

| No. | Element              | Used for                                                                                                                  |
| --- | -------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| (1) | **Available fields** | The fields of this request type. Click one to add it to the form                                                          |
| (2) | Text, table, image   | Drag onto the canvas to add a free element                                                                                |
| (3) | Canvas               | An A4 page. The pink border is the 10 mm margin; do not place content there                                               |
| (4) | **Field list**       | Every element on the form. Click to select, drag to reorder. A lock icon marks fixed text or a fixed image                |
| (5) | **Copy from…**       | Takes the form of another type; see [section 8](#8-copy-the-form-from-another-type)                                       |
| (6) | **Reset**            | Goes back to the last saved version and drops every change after it                                                       |
| (7) | **Save form**        | Saves the design to the draft                                                                                             |
| (8) | **Close**            | Returns to the tab. Unsaved changes are kept until you leave the tab                                                      |

Use the black bar at the bottom of the canvas to zoom in, zoom out, fit the width, or fit the height. Use the **…** button to add or delete pages.

---

## 3. Add a field to the form

1. Type the field name in the search box (1). Vietnamese accents are not needed, for example `tong tien`. You can also search by field code.
2. Click the field you want to add (2).
3. The field appears **below the lowest element on page 1** (3). Drag it to the position you want.

![Adding the Total amount in words field: (1) search box, (2) the clicked field is now dimmed, (3) the new field on the canvas](/static/img/bieu-mau-de-nghi-thanh-toan-03-them-truong.png)

A field that is already on the form is dimmed. Hover over it to see "Already on the form.".

**Field groups:**

| Group                   | Examples                                                                                                                                       |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Request**             | Request ID, Created date, Total amount, Total amount in words, requester information, amounts already advanced / to be paid / to be refunded   |
| **Overview**            | The fields of the Overview step                                                                                                                |
| **Expense information** | The fields of the Expense Breakdown general information area                                                                                   |
| **Payment**             | The payment method and the shared fields of the Payment step                                                                                   |
| **Repeating sections**  | The Expenses, Beneficiaries, and Approval process tables                                                                                       |

A field added from the list prints only its **value**, not its name. To put text in front of it, see [section 5](#5-fixed-text-and-text-with-values).

---

## 4. Adjust position and text style

Click an element on the canvas. The panel on the right changes to **Edit field**.

![Editing the Requester field: (1) selected field, (2) delete button, (3) X and Y position, (4) Width and Height, (5) font, font size, letter spacing, (6) formatting and alignment](/static/img/bieu-mau-de-nghi-thanh-toan-04-thuoc-tinh-truong-chu.png)

| No. | Item                                         | Meaning                                                                                                    |
| --- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| (1) | Selected field                               | Drag to move it; drag the blue dots to resize it                                                           |
| (2) | **×**                                        | Removes the field from the form. The request data is not affected                                          |
| (3) | **X**, **Y**                                 | Distance in mm from the left and top edges of the page. Use these to line elements up precisely            |
| (4) | **Width**, **Height**                        | Size of the text box (mm)                                                                                  |
| (5) | **Font**, **Font size**, **Letter spacing**  | Text style                                                                                                 |
| (6) | **Formatting**                               | Strikethrough, underline, align left / center / right / justify, align top / middle / bottom               |
| –   | **Alignment**                                | Aligns an element to the page, or aligns several selected elements with each other                         |
| –   | **Text overflow**, **Auto-fit font size**    | What to do when the content is longer than the box                                                         |

- **Do not change the Name or Type** of a field taken from the list. The system uses this name to find the value.
- Make the box wider than the content you expect. Real supplier names and payment purposes are usually longer than the sample values.
- To go back to the Field list, click the three-line button in the left corner of the panel.

---

## 5. Fixed text and text with values

### Text with values

A text box can contain both text and values. A value is written inside double curly brackets: `{{field code}}`.

1. Add a field from the list, for example **Total amount in words**. The box shows `{{request.totalInWords}}`.
2. Double-click the box to edit the text.
3. Type your text and keep the part in brackets as it is: `In words: {{request.totalInWords}}`.
4. Click outside the box to finish.

![Edited text box: (1) the "In words:" label (Bằng chữ:) in front of the total amount in words](/static/img/bieu-mau-de-nghi-thanh-toan-05-nhan-va-bien.png)

One box can contain several values, for example `{{request.id}} dated {{request.createdAt}}`. Do not guess the codes: add the field from the list, then copy the part in brackets.

### Fixed text

To edit existing text such as the title, the organization name, or the declaration: select the box, check **Editable** if you cannot edit it yet, then double-click and type the new text.

To add new text: drag the text button from the bar on the left of the canvas onto the page, double-click it, and type.

> **Uncheck Editable when you finish typing.** A text box without `{{…}}` that still has Editable checked is treated as a box waiting for data, so it **prints empty** even though you see the text on the canvas. A box that contains `{{…}}` is not affected.

---

## 6. Expense, beneficiary, and approval process tables

These three tables are in the **Repeating sections** group. Each row of data prints as one row of the table, and a long table continues on the next page automatically.

| Table                | Default columns                                    | Each row is                                    |
| -------------------- | -------------------------------------------------- | ---------------------------------------------- |
| **Expenses**         | Expense description, Total amount                  | One expense                                    |
| **Beneficiaries**    | Account number, Recipient name, Bank name, Amount  | One person receiving money                     |
| **Approval process** | No., Content, Signature                            | One approval step. These three columns are fixed |

**Table** fields that you create in Request Flow can also be added from the list as a table.

### Choose the columns to show

1. Click the table (1) on the canvas.
2. In the **Edit field** panel, scroll down to **Visible columns** at the end.
3. Check the columns to print (2) and uncheck the ones you do not need.
4. Click **↑ / ↓** (3) to change the column order.

![Choosing columns for the Expenses table: (1) selected table, (2) checkbox of the Budget Item column, (3) reorder buttons](/static/img/bieu-mau-de-nghi-thanh-toan-06-cot-cua-bang.png)

- When you add or remove a column, the columns **share the width equally again**. Select all the columns first, then double-click the table and drag the lines between columns to adjust their widths.
- Avoid printing too many columns on a portrait A4 page. Four to five columns are easy to read.
- For an expense with several allocation lines, each allocation prints as one line of text in the same cell.

### Other table options

| Option                                              | Used for                                                                                          |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Show header**                                     | Prints the row of column names                                                                    |
| **Repeat header on each page**                      | Prints the column names again on the following pages. Turn it on when the table can be long       |
| **Table style**, **Header style**, **Column style** | Borders, colors, font size, horizontal alignment of each column. Align amount columns to the right |

> Do not use the table button in the bar on the left to print request data. A table created with that button is not linked to any data, so it is reported as unavailable. Add tables from the list of available fields instead.

---

## 7. Logo and images

**Change the logo:**

1. Click the logo on the canvas.
2. Check **Editable**.
3. Double-click the logo, then click the small **x** button in the top-left corner of the image to remove the old image.
4. Click the empty box and choose the new image file.
5. Adjust **Width** and **Height**. **Image fit** decides how the image fits the box.

**Add another image:** drag the image button from the bar on the left of the canvas onto the page, then choose a file.

Large images are reduced automatically when you save and stay sharp enough for printing.

---

## 8. Copy the form from another type

1. Click **Copy from…** in the designer.
2. Select the source type (1).
3. Read the check result (2): fields that the type you are editing does not have, which will therefore print empty.
4. Click **Copy form** (3).

![Copy form dialog: (1) source type, (2) three fields that will be empty, (3) Copy form button](/static/img/bieu-mau-de-nghi-thanh-toan-07-sao-chep-bieu-mau.png)

The design on the canvas is replaced **entirely** but is not saved yet. If some fields cannot be used, a warning (1) lists their codes. Delete those boxes together with their labels, or click **Reset** (2) to go back to the old design.

![After copying: (1) Some fields are unavailable warning, (2) Reset button](/static/img/bieu-mau-de-nghi-thanh-toan-08-truong-khong-kha-dung.png)

This warning **does not block** saving or publishing, so resolve everything before you publish.

---

## 9. Save and publish

1. Click **Save form**. The message "Payment request form saved." appears.
2. Click **Close** and review the preview. If the form has several pages, scroll through all of them.
3. The label at the top of the page says "Unpublished changes" (1). Click **Publish** (2) and confirm.

![After saving the form: (1) Unpublished changes label, (2) Publish button](/static/img/bieu-mau-de-nghi-thanh-toan-09-phat-hanh.png)

Publishing applies **every** saved change of the request type, including changes on other tabs.

If you leave the tab without saving, the system asks "Discard unsaved changes to the payment request form?". Choose **Continue editing** to go back and save, or **Leave without saving** to discard them.

---

## 10. The form after submission

- When a request is submitted, the system creates a PDF from the form of the **version at submission** and seals it with a digital signature.
- The file is created again when someone signs an approval, when a condition in the approval flow is decided, and when a returned request is resubmitted.
- In the Approval process table, the signature cell prints the signature image with the signing time and the signer's name. A step that may not run is marked "(if applicable)".
- A submitted request **does not switch to the new form** when you publish another version.
- Download the file with **Download signed form** on the request details page. Recipients can check the original file on the **[Verify signed document](../verify/signed-form.md)** page without signing in.

---

## 11. Complete example: print the amount in words

**Requirement:** print "In words: …" below the Total line, and add the Budget Item column to the expense table.

1. Open **Configuration › Request Types**, click the pencil icon, select the **Payment Request Form** tab, and click **Edit form**.
2. Type `total` in the search box and click **Total amount in words**. The field is placed at the bottom of the page.
3. Double-click the new box and change it to `In words: {{request.totalInWords}}`.
4. Drag the box up to just below the **Total** line. If there is not enough room, move the sections below it down first.
5. Click the **Expenses** table, scroll to **Visible columns**, check **Budget Item**, and use **↑** to move the column to the middle.
6. Click **Save form**, then **Close**. Check the preview: no text is cut off and nothing overlaps.
7. Click **Publish** and confirm.
8. **Check:** submit a test request, open the form, and compare the amount in words and the Budget Item column.

---

## 12. Common errors

| Symptom                                         | Cause and fix                                                                                                                                  |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Saved, but new requests still print the old form | You have not **Published** yet                                                                                                                |
| Submitted requests still print the old form     | Expected: requests keep the version from when they were submitted                                                                              |
| "Some fields are unavailable" warning           | The field was deleted or its code was changed in Request Flow, or it was copied from another type. Delete that box, or add the field again from the list |
| Text is visible on the canvas but prints empty  | The fixed text box still has **Editable** checked. Uncheck it                                                                                  |
| A field prints empty without any warning        | The requester did not fill it in, or the field is hidden by a condition                                                                        |
| A row count prints where a table should be      | A Table field was placed in a text box. Delete the box and add the field again from the list                                                   |
| A new field is not in the list                  | Check that you clicked **Apply** and **Save** for the field on the Request Flow tab, then reopen the designer                                  |
| Text is cut off or overlaps                     | Increase **Width** and **Height**, change **Text overflow**, or turn on **Auto-fit font size**                                                 |
| Column widths became equal again                | A column was just added or removed. Adjust the widths after you have selected all the columns                                                  |
| The design is broken and you want to go back    | Not saved yet: click **Reset**. Already saved: click **History** at the top of the page, select a version, click **Restore**, then **Save** and **Publish**. Restoring also affects the other tabs, and it cannot bring back the default form if the form was never edited in that version |
| "Could not save the payment request form."      | Check your network connection and save again. If you just added a large image, try a smaller one                                               |

---

**See also:** [Request flow](request-flow.md) · [Approval flow](approval-flow.md)
