There are two ways to show the subscription forms on your website.  
* Using widget
* Using shortcode

## Widget
Go to `Appearance > Widgets` from the sidebar. Drag the `Mailchimp Subscribe` widget to your desired widget area. Then add a title and choose the [form](https://github.com/choobs/choobs-wp-mailchimp/wiki/Add-Edit-Subscription-Form) you want to show in this area. That's it!

## Shortcode
Shortcodes are useful if you want to add your form within the template or within a post body. Grab the shortcode of your desired [form from the list](https://github.com/choobs/choobs-wp-mailchimp/wiki/Add-Edit-Subscription-Form). Then add the shortcode anywhere in your post like `[choobs-wp-mailchimp id="YOUR_FORM_ID"]`.

If you want to add the shortcode in your template, use the following PHP code:
```php
<?php echo do_shortcode('[choobs-wp-mailchimp id="YOUR_FORM_ID"]'); ?>
```

[&laquo; Create Subscription Form(s)](https://github.com/choobs/choobs-wp-mailchimp/wiki/Add-Edit-Subscription-Form)