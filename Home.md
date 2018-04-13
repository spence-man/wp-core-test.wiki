This is the proposed procedure to remove the plugin along with any relevant code & database data.

**Basics Steps to Remove Social Metrics Tracker Plugin**

1. Go through Admin panel and uninstall plugin.
1. Remove authors page in Admin panel
1. Make code changes
    * Delete the plugin code in the github repository
    * Remove styles/html/php related to plugin
1. Deploy branch

***

**Steps In detail**

1. Go through Admin panel and uninstall plugin.
    * In `wp-config.php`, allow plugin modification: `define('DISALLOW_FILE_MODS', false);` . This allows the option to delete the plugin.
    * In `wp-config.php`, bypass FTP credential request when deleting plugin: `define('FS_METHOD', 'direct');`
    * In WP Admin, go to Network Admin > Plugins
      * Deactive Social Metrics Tracker plugin
      * Delete Plugin via on screen option

> The plugin has an `uninstall.php` script and will run automatically when the users deletes the plugin. [source: uninstall-methods](https://developer.wordpress.org/plugins/the-basics/uninstall-methods/#method-2-uninstall-php)
This un-install script has $wpdb queries that will delete data associated with this plugin.
 
2. Remove authors page in Admin panel
    * In WP Admin, go to Pages menu 
    * delete "Authors" page
    * Empty trash

> Addendum A . See additional notes below

3. Make code changes
    * Delete the plugin code in the github repository
    * Remove styles/html/php related to plugin
4. Deploy branch


***

**_Addendum A._**

**Authors page**

This page, https://blogs.chapman.edu/authors, shows the breakdown of award categories from the social metrics tracker. Seems that this page was setup this way using a custom template (`author_directory.php`).
   
I discovered that the page is possibly created through the wp admin panel. After I deleted this page using the admin panel & emptied the trash, it removed the /author url & also removed the database data related to it. [source: page-template-files](https://developer.wordpress.org/themes/template-files-section/page-template-files/#creating-custom-page-templates-for-global-use)

I verified that the DB data was removed with: `select * from wp_posts where post_title='authors' and post_type='page';`

When user visits, https://blogs.chapman.edu/authors it shows 404 Not Found, which is expected.
