### Requirements
1. Composer
2. Node.js to install NPM
3. Git
4. PHP 7+
5. LARAVEL Familiarity
6. MySQL
7. phpStorm (optional)

### Setup Local Apache Development for Windows using Xampp
1. Download [Xampp](https://www.apachefriends.org/index.html) with php 7+.
2. Follow the installation instruction.
3. Run Xampp and run MySQL and Apache if you encounter issue running the apache that would probably a port issue.
   Other application might be using the port like "skype" which is common. We just need to listen to another port.

### Cloning Forever BC repository
1. Make sure you have git installed in your system.
2. go to the Xampp folder locate htdocs folder `C:/xampp/htdocs/laravel` and run a terminal on that folder.
3. terminal: git clone https://github.com/bcgoodmate/foreverbc.git.
4. terminal: git checkout development  - we need to make sure we are working on a development branch.
5. Done. For other git commands check this [gist](https://gist.github.com/tidalgo22/76e6dc503c5ead150eede67ab72b5be0)

### Set-up local virtual host
1. Open XAMPP Control Panel then click Apache > Config > Apache (httpd.conf) and add `Listen 81`
2. Go to C:\xampp\apache\conf\extra then open file "httpd-vhosts.conf" and add code

```
<VirtualHost *:81>
    ServerAdmin webmaster@dummy-host2.example.com
    DocumentRoot "C:/xampp/htdocs/laravel/foreverbc/public/"
	ServerName dummy-host2.example.com
</VirtualHost>
```
3. Restart Apache

### Installation Guide
1. Terminal: `composer install`
2. Terminal: `npm install`
3. Create a .env file base on the .env.example file manually by running: `cp .env.example .env`
```
DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=egigmo
DB_USERNAME=root
DB_PASSWORD=
```
4. Configure the .env file make sure the database properties value are right.
5. Terminal: `php artisan key:generate`
6. Terminal: `php artisan setup:foreverBC` this will run a migration and setup the page builder starter page.
7. Done.

### File Permissions
`sudo chmod -R 777 /var/www/html/try/storage/`

`sudo chmod -R 777 /var/www/html/try/public/site/`


#### Bug Installation Fixes
Issue: http://localhost/phpmyadmin mysqli_real_connect(): (HY000/1045): Access denied for user 'pma'@'localhost' (using password: NO)

Solution: Open file "C:\xampp\phpMyAdmin\config.inc.php" and change host entry 127.0.0.1 to localhost or even the IP address of the server.