# Shopify Connector v3.02.07 Release Notes

_Release Date: November 29, 2026_

---

## Bug Fixes and Performance Enhancements

### Orders With an Order-Level Discount and a Zero-Priced Line Item Failing to Download

Shopify orders that included an order-level discount with a line item priced at $0.00 (such as a free gift) could fail to download into Counterpoint.

- Each discounted line on these orders got its own discount record, but a $0.00 line reused the sequence number of the line before it. That duplicate sequence number caused the order import to fail.
- The connector now advances both the discount sequence number (`DISC_SEQ_NO`) and the line sequence number (`LIN_SEQ_NO`) for every line in the `PS_DOC_DISC` table, so each discount record is unique and matches its line.
- Orders that failed for this reason download on the next sync run after the update.

### Profit Center Method Overwritten by the Install Script

The connector's SQL install script runs during installations and updates to set up the Counterpoint pay codes, tax authority rule, and store settings that the connector uses. When accounting profit centers are in use, the default profit center method is Store. For clients who had set the method to None, the v3.01.09 upgrade on September 9, 2026 unexpectedly overwrote it to Store.

- The profit center method controls which profit center Counterpoint uses when it posts to an account, so an unintended change could cause Shopify payments and distributions to post to a different general ledger account.
- The install script now sets the profit center method to Store only when profit centers are in use and the assigned account is a main account. Otherwise, the existing setting is kept.
- This update does not change settings that were already overwritten. After updating, review the profit center method on the `EC_SHOPIFY` pay code, the related tax authority rule, and your store configuration settings, and correct any that were changed by the v3.01.09 update.
- Account setup in the install script could also create accounts with placeholder text still in the name, such as `%@PARAM_PAY_IN_ACCT_`. The script now checks the full placeholder, so these accounts are no longer created.

### Log File Size and Retention Settings Ignored

The **Shopify Configuration** screen includes settings for the log file size and the number of log files to keep, but these settings were not being respected.

- The connector now reads `LOG_MAX_FILE_SIZE` and `LOG_MAX_FILES_TO_KEEP` from the `USER_SHOPIFY_CONFIG` table when the service starts.
- Changes take effect only after the connector service is restarted.
- The default of 10 MB and 10 files is recommended for most installations. If a temporary increase is needed for a troubleshooting case, contact Rapid, and we will evaluate the storage available on your server.
- If the values cannot be read or are not greater than zero, the connector uses the defaults of 10 MB and 10 files, so the service still starts.
- If you have multiple Shopify websites or accounts, the connector uses the highest value entered across them for each setting (because all accounts share one log file).
