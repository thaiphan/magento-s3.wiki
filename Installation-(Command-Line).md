These are the recommended instructions on how to your Magento instance to sync images to S3 using my extension.

## Step 1: Configure Magento to use your S3 bucket

You need to run the `s3_config.php` shell script in order to register your S3 bucket with Magento.

    cd /path/to/magento/shell

    php s3_config.php \
        --access-key-id XXXXXXXX \
        --secret-key XXXXXXXX \
        --bucket XXXXXXXX \
        --region XXXXXXXX

## Step 2: Upload all pre-existing images to your S3 bucket

You need to run the `s3_export.php` shell script in order to upload all your pre-existing uploaded images, e.g. category images, product images, etc., to S3. This might take a while.

    cd /path/to/magento/shell

    php s3_export.php

## Step 3: Enable S3 integration for your Magento instance

Once you have successfully uploaded all your images to S3, you can turn on the extension. Enjoy!

    cd /path/to/magento/shell

    php s3_enable.php --yes