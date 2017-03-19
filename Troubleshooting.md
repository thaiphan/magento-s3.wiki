Here are some troubleshooting tips, you might want to consider if you're having problems with the extension.

## Update web server configuration (Nginx)

This extension takes advantage of a lot of the same functionality of Magento's built-in database file storage system. As such, you may need to update your web server configuration to rewrite all media URLs if you're using Nginx, e.g. http://www.yoursite.com/media/catalog/product/t/h/this-is-a-test.jpg, to use Magento’s get.php file instead of index.php.

If you're using Nginx then you should have a location block that should look something like the below:

    location /media/ {
        try_files $uri $uri/ /get.php$is_args$args;
    }

## Create a GitHub issue

I occasionally check out the [issues list](https://github.com/thaiphan/magento-s3/issues) for anything new so it's a good place to discuss any problems you might be having.

## Send a support email

If you need assistance with setting up my extension, feel free to send us a support email at thai@outlook.com.