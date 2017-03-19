These are the instructions on how to set up my S3 extension using Magento's admin interface. If everything goes well then Magento will start uploading images to S3.

**Note:** I highly recommend that you use the [command line tools](https://github.com/thaiphan/magento-s3/wiki/Installation-(Command-Line)) I have provided to set up this extension. The admin interface is very unreliable.

**Note:** Please make sure to back up your media files before you run these instructions! You never know what might happen!

## Step 1: Configure Magento to use your S3 bucket

Your S3 bucket needs to first be registered by the extension. You can do this by navigating to `System → Configuration → Thai's Extensions → S3` in the Magento admin panel.

You will need to provide a valid AWS access key ID, a valid AWS secret access key, your S3 bucket and your S3 bucket's region.

![](http://i.imgur.com/dpqFuMF.png)

## Step 2: Upload all pre-existing images to your S3 bucket

**Note:** This built-in Magento feature is very unreliable. I recommend you use the [command line tools](https://github.com/thaiphan/magento-s3/wiki/Installation-(Command-Line)) instead to upload your images.

After registering your S3 details, you need to now sync all your previously uploaded images to S3. This can be done by navigating to `System → Configuration → Advanced → System → Storage Configuration` for Media.

Change the **Media Storage** field to **Amazon S3**.

![](http://i.imgur.com/y3hLCDB.png)

The **Synchronize** button will now be activated. You need to press the button and wait for the upload to complete (this might take a while).

## Step 3: Enable S3 integration for your Magento instance

Once you have finished synching all your images to S3, press the **Save** button. You are now integrated with S3. Enjoy!