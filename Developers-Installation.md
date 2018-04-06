# Requirements
1. Composer
2. NPM
3. PHP 7+
4. LARAVEL Familiarity
5. MySQL

# Cloning Forever BC repository
1. Make sure you have git installed in your system.
2. go to the Xampp folder locate htdocs folder and run a terminal on that folder **if you haven't setup local development check the below instruction for windows user.**.
3. terminal: git clone https://github.com/bcgoodmate/foreverbc.git.
4. terminal: git checkout development  - we need to make sure we are working on a development branch.
5. Done. for other git commands check this [gist](https://gist.github.com/tidalgo22/76e6dc503c5ead150eede67ab72b5be0)

# Installation Process
1. Terminal: composer install
2. Terminal: npm install
3. Terminal: php artisan key:generate
4. Create a .env file base on the .env.example file
5. Configure the .env file make sure the database properties value are right.
6. Terminal: php artisan migrate
7. Done.

# Setup Local Apache Development for Windows using Xampp
1. Download [Xampp](https://www.apachefriends.org/index.html) with php 7+.
2. Follow the installation instruction.
3. Run Xampp and run MySQL and Apache if you encounter issue running the apache that would probably a port issue.
   Other application might be using the port like "skype" which is common once. We just need to listen to another port.


