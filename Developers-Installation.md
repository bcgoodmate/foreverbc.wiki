### Requirements
1. Composer
2. Node.js to install NPM
3. Git
4. PHP 7+
5. LARAVEL Familiarity
6. MySQL

### Setup Local Apache Development for Windows using Xampp
1. Download [Xampp](https://www.apachefriends.org/index.html) with php 7+.
2. Follow the installation instruction.
3. Run Xampp and run MySQL and Apache if you encounter issue running the apache that would probably a port issue.
   Other application might be using the port like "skype" which is common. We just need to listen to another port.

### Cloning Forever BC repository
1. Make sure you have git installed in your system.
2. go to the Xampp folder locate htdocs folder and run a terminal on that folder.
3. terminal: git clone https://github.com/bcgoodmate/foreverbc.git.
4. terminal: git checkout development  - we need to make sure we are working on a development branch.
5. Done. For other git commands check this [gist](https://gist.github.com/tidalgo22/76e6dc503c5ead150eede67ab72b5be0)

### Installation Guide
1. Terminal: composer install
2. Terminal: npm install
3. Terminal: php artisan key:generate
4. Create a .env file base on the .env.example file 
(You can always generate .env file manually by running: `cp .env.example .env`)
5. Configure the .env file make sure the database properties value are right.
6. Terminal: php artisan migrate
7. Done.

