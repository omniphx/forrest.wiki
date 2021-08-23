If you want to disable a Salesforce product, you'll probably have to modify the `sf_products` table and manually change the `enabled` column to `0`.

We had Nick disable a couple products in SF and then ran the `extract:sf-products` and `extract:sf-product-families` artisan scripts. That did not remove the product automatically. Updating the database table did the trick, however.