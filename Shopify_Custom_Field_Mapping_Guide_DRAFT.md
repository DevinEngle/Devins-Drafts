# Custom Field Mapping Guide: Items and Customers

This guide explains how the Shopify Custom Field Mapping tables send Counterpoint data to Shopify. Item mapping and customer mapping use the same design. The two tables differ only in the Counterpoint records they read and the Shopify objects they update. The configurations of the mapping tables are unique to each client. The examples provided below are only samples.

## Before you begin

WARNING: This guide is intended only as a refresher for clients who have been trained on this feature at a technical level.

An invalid table name, column name, or lookup value in any mapping row can cause all syncing to fail. An incorrect mapping can cause valuable data to be overwritten on Shopify. Check every entry carefully before you save it.

Rapid strongly recommends that a Rapid programmer make these changes. At a minimum, contact Rapid for a consult before adding, changing, or removing any mapping row.

## Overview

A custom field mapping tells the connector which Counterpoint value to send to Shopify and which Shopify metafield receives it. These mappings are managed within Counterpoint, in the Shopify Custom Field Mapping screens.

- Item mapping sends values from Counterpoint item records to Shopify product metafields.
- Customer mapping sends values from Counterpoint customer records to Shopify customer metafields.

Counterpoint is the source of truth. On each sync, the mapped Shopify metafield is updated with the current Counterpoint value, which overwrites the value already stored in Shopify.

## Items and customers at a glance

| Item | Customer |
| --- | --- |
| Source record: IM_ITEM (item record) | Source record: AR_CUST (customer record) |
| Destination: Shopify product metafields | Destination: Shopify customer metafields |
| Mapping table: USER_SHOPIFY_CUSTOM_FIELD_MAPPING | Mapping table: USER_SHOPIFY_CUSTOMER_CUSTOM_FIELD_MAPPING |
| Overwrites the Shopify product value on the next sync | Overwrites the Shopify customer value on each customer sync |
| Metafield type must be Single line text | Metafield type must be Single line text |

## Column reference

Each row in a mapping screen has six columns.

| Column | Stored as | What it controls |
| --- | --- | --- |
| Account Name | ACCOUNT_NAME | The account that the row applies to. |
| Counterpoint Table Name | TABLE_NAME | For a direct mapping, the record's own table (IM_ITEM or AR_CUST). For a lookup mapping, the lookup table (for example, IM_CATEG_COD or AR_CATEG_COD). |
| Counterpoint Column Name | COLUMN_NAME | For a direct mapping, the column whose value is sent. For a lookup mapping, the code column on the item or customer record that is matched in the lookup table. |
| Shopify Custom Field | ECOMM_FIELD_NAME | The key of the Shopify metafield that receives the value, without the namespace. For example, the key subcategory_code is entered for the metafield rapid.subcategory_code. It must match a metafield definition in Shopify. |
| Lookup Key | TABLE_KEY | Blank for a direct mapping. For a lookup mapping, the column in the lookup table that is matched against the record's code. |
| Lookup Value | REF_TABLE_COLUMN_NAME | Blank for a direct mapping. For a lookup mapping, the column in the lookup table whose value is sent to Shopify. |

## Direct and lookup mappings

### Direct mapping

Leave Lookup Key and Lookup Value blank. The connector reads the column from the table you name and sends the stored value to Shopify as it is.

Item example:

| Column | Value |
| --- | --- |
| Counterpoint Table Name | IM_ITEM |
| Counterpoint Column Name | CATEG_COD |
| Shopify Custom Field | category_code |
| Lookup Key | (blank) |
| Lookup Value | (blank) |

Result: the item's category code, for example APPAREL, is sent to Shopify.

### Lookup mapping

Fill in Lookup Key and Lookup Value. The connector takes the code on the item or customer record, finds the matching row in the lookup table, and sends a different column from that row.

Item example:

| Column | Value |
| --- | --- |
| Counterpoint Table Name | IM_CATEG_COD (the lookup table) |
| Counterpoint Column Name | CATEG_COD (the code on the item record) |
| Shopify Custom Field | category |
| Lookup Key | CATEG_COD (the column in the lookup table matched against the item's code) |
| Lookup Value | DESCR (the column in the lookup table that is sent) |

Result: if an item has CATEG_COD set to APPAREL, and the description for APPAREL in the lookup table is "Apparel and Accessories", the description is sent to Shopify.

Customer example: the same pattern applies, with AR_CATEG_COD as the lookup table and CATEG_COD on the customer record as the code. The description of the customer's category code is sent to Shopify.

### Mapping both the code and the description

You can send both values for the same source column by creating two rows:

- One direct row, such as Shopify Custom Field "category_code", with no lookup values.
- One lookup row, such as Shopify Custom Field "category", with Lookup Key and Lookup Value filled in.

Each row must have its own Shopify Custom Field name. Use a descriptive value when the data is meant for customers to see. Use a stable code when an automation needs a fixed identifier. Mapping both gives you each value for its own purpose.

## Setup

### Define the metafield in Shopify

A metafield must be defined in Shopify before Counterpoint can sync values to it. This applies to both items and customers.

1. In Shopify, go to Settings, then Metafields and metaobjects, and then select Products (for items) or Customers (for customers).
2. Create a new metafield definition.
3. Set the namespace to match the Namespace value in your Shopify Configuration Table. Most clients use "rapid," but confirm the value for your account with Rapid.
4. Set the key to any name you want. Enter this key, without the namespace, in the Shopify Custom Field column of the mapping row.
5. Set the type to **Single line text**. No other type works with this feature.

The namespace and type cannot be changed after a definition is created. If either needs to change, create a new field instead of editing the existing one, and then update the mapping row to use the new field.

### Items

1.Confirm that Items Up is enabled in your Shopify configuration.
2. Define the product metafield as described above.
3. In Counterpoint, open Shopify Custom Field Mapping and add one row for each field, as described in the instructions above. 
4. Trigger a resync on an item. The mapped product values are overwritten in Shopify on the next sync for all items in the sync queue.

### Customers

1. Confirm that Customers Up is enabled in your Shopify configuration.
2. Define the customer metafield as described above.
3. In Counterpoint, open the Shopify Customer Custom Field Mapping and add one row for each field, as described in the instructions above. 
4. Trigger a resync on a customer. The mapped product values are overwritten in Shopify on the next sync for all customers in the sync queue.


## Sync behavior and changes

- Changes to a mapping row take effect on the next sync.
- Removing a mapping row stops future updates for that metafield. Values already in Shopify remain as they are.

## Limitations

- The mapping tables send data to metafields only. They do not change native Shopify properties, such as prices, names, tags, or notes.
- Mapped metafields must use the Single line text type. No other type works with this feature.
- Each Shopify metafield must exist as a definition in Shopify, with a namespace that matches your Shopify Configuration Table, before a mapping row can send values to it.
