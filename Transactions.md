[WIP] This feature has not been released yet.

This plugins tracks transactions between GravityForms and Zaaksysteem, the WordPress admin contains a hidden page where you can view those transactions.

## Capabilities

The transactions can be viewed by granting the following capabilities:

```sh
wp cap add <role> edit_owc_zgw_transaction
wp cap add <role> read_owc_zgw_transaction
wp cap add <role> delete_owc_zgw_transaction
wp cap add <role> edit_owc_zgw_transactions
wp cap add <role> edit_others_owc_zgw_transactions
wp cap add <role> publish_owc_zgw_transactions
wp cap add <role> read_private_owc_zgw_transactions
wp cap add <role> delete_owc_zgw_transactions
wp cap add <role> delete_private_owc_zgw_transactions
wp cap add <role> delete_published_owc_zgw_transactions
wp cap add <role> delete_others_owc_zgw_transactions
wp cap add <role> edit_private_owc_zgw_transactions
wp cap add <role> edit_published_owc_zgw_transactions
wp cap add <role> create_owc_zgw_transactions
```

## Mailer

You can opt-in to receiving status emails for any unsuccessful transactions in the last 24 hours.

```php
add_filter('owc_zgw_transaction_report_recipient_email', function() {
    return 'recipient@example.com';
});
```

If you wish you can trigger the mail manually via the WP-CLI:

```sh
wp cron event run owc_zgw_transaction_report
```

## Cleaner

By default transactions are deleted 30 days after they were made. You can change this value by using the following filter:

```php
add_filter('owc_zgw_transaction_cleanup_days', function() {
    return 30;
});
```


If you wish you can trigger the cleanup manually via the WP-CLI:

```sh
wp cron event run owc_zgw_transaction_cleaner
```
