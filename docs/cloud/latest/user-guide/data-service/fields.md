---
id: fields
title: "Fields"
sidebar_label: "Fields"
sidebar_position: 2
description: "View the fields of an entity, add a new field and change the order of fields in Data Service."
displayed_sidebar: cloudSidebar
---

# Fields

Fields define the columns of an entity, for example a tax code or a supplier name. Use the **Fields** tab to see the fields of an entity and to add new ones.

## View the fields of an entity

1. On the **Entities** page, click the name of the entity. The **Fields** tab opens ①.
2. Read the list of fields. System built-in fields ③ are added automatically to every entity.

   ![Fields tab of an entity with the field list, system built-in fields and action buttons](/static/img/cloud/user-guide/4-2-fields.webp)

To edit or delete a field that you created, click **⋮** ② at the end of its row. To change the order of the fields, click **Order field** ④.

## Add a field

1. On the **Fields** tab, click **Add field** ⑤.
2. Enter the following information:

   | Field | Description |
   | --- | --- |
   | **Display Name** ① | The name that users see, for example **Tax Code**. Required. |
   | **Name** ② | The technical name. It fills in from the display name. Check it before you save. Required. |
   | **Type** ③ | The data type of the field: **Text**, **Yes-No**, **Number** or **Date-Time**. Required. |

3. Select the options ④ that apply:


   | Option | Description |
   | --- | --- |
   | **Role Based Field Access** | Turns on role-based access for this field. |
   | **Required Field** | The field must have a value. |
   | **Indexed** | Marks the field as indexed. |

4. Optional: click **More detail** ⑤ to show more settings.
5. Click **Save** ⑥.

   ![Add field dialog: display name, name, type, options, More detail and Save](/static/img/cloud/user-guide/4-2-add-field.webp)

## Field types

| Type | Use it to store |
| --- | --- |
| **Text** | A small amount of text. |
| **Number** | A numeric value. |
| **Yes-No** | A choice between Yes and No. |
| **Date-Time** | A value that includes a date and a time. |

## Related topics

- [Entities](./entities.md)
- [Data](./data.md)
