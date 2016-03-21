0.4 introduces changes to the directory structure.

You can copy a 0.4 installation over a 0.3 installation, and then use the upgrade function from the new admin panel to move and/or delete files as needed. For this to work, please make sure the php user (eg: www-data on ubuntu) can write to your JournalTouch installation directory.

take a look at admin/upgrade/versions/upgrade_0.4.php to see which files get moved or deleted