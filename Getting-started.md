# Getting started
After the package is correctly installed, you need to generate the migration.

`php artisan comment:migration`

It will generate the <timestamp>_create_comments_table.php migration.
You may now run it with the artisan migrate command:

`php artisan migrate`

After the migration, one new table will be present, comments.