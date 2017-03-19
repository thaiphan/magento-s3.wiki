These are the recommended instructions on how to your Magento instance to sync images to S3 using my extension.

## Step 1: Configure

    cd /path/to/magento/shell
    php s3_config.php --access-key-id XXXXXXXX \
        --secret-key XXXXXXXX \
        --bucket XXXXXXXX \
        --region XXXXXXXX

## Step 2: Export

    cd /path/to/magento/shell
    php s3_export.php

## Step 3: Enable

    cd /path/to/magento/shell
    php s3_enable.php --yes