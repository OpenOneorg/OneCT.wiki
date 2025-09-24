**Required Software**:
- Apache web server
- PHP version 7.2 or higher
- MySQL database version 8 or higher

**Installation Guide**
1. Import the database dump from the onect.sql file.
2. Configure the database connection in the include/db.php file and, if necessary, modify the parameters in include/config.php.
3. Log in to admin@admin.org and change the password (default: admin).

### Updating
When upgrading OneCT, you can import the new_onect.sql dump, which contains only the database structure changes from the old version to the new one.