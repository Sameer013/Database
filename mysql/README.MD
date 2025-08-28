# PhpMyAdmin Common Issues & Fixes

This guide covers common issues encountered while using PhpMyAdmin and how to resolve them.

---

## 1. Increasing Upload Size in PhpMyAdmin

When importing large SQL files into PhpMyAdmin, you may encounter upload size limitations.  
To fix this, update the PHP configuration file:

1. Open the PHP configuration file (`php.ini`).  
   The path depends on your PHP version. For example:
   ```bash
   sudo nano /etc/php/8.4/apache2/php.ini
   ```
   > Replace `8.4` with your installed PHP version.

2. Increase the following parameters:
   ```ini
   post_max_size = 50M
   upload_max_filesize = 100M
   ```

3. Restart Apache for changes to take effect:
   ```bash
   sudo systemctl restart apache2 #debian based
   sudo systemctl restart httpd #rhel based
   ```

---

## 2. Error: `#1418 - This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA...`

While importing a database, you may see this error:

```
#1418 - This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA 
in its declaration and binary logging is enabled 
(you might want to use the less safe log_bin_trust_function_creators variable)
```

### Solution:

1. Log in to the MySQL console as root:
   ```bash
   mysql -u root -p
   ```

2. Run the following command:
   ```sql
   SET GLOBAL log_bin_trust_function_creators = 1;
   ```

3. Exit MySQL:
   ```sql
   exit;
   ```

> ⚠️ **Note:** This setting will reset after a MySQL restart. To make it permanent, add the following line under `[mysqld]` in your `my.cnf` or `mysqld.cnf`:
> ```ini
> log_bin_trust_function_creators = 1
> ```

---

## 🧑‍💻Author
- Sameer

## References

- [PHP Documentation](https://www.php.net/manual/en/ini.core.php)  
- [MySQL Documentation](https://dev.mysql.com/doc/)  
