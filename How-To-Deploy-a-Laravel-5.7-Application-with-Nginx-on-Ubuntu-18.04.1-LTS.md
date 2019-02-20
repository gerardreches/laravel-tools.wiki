# Index

* [Step 1: Starting with DigitalOcean](https://github.com/gerardreches/laravel-tools/wiki/How-To-Deploy-a-Laravel-5.7-Application-with-Nginx-on-Ubuntu-18.04.1-LTS/_edit#step-1-starting-with-digitalocean)
* [Step 2: Creating your server](https://github.com/gerardreches/laravel-tools/wiki/How-To-Deploy-a-Laravel-5.7-Application-with-Nginx-on-Ubuntu-18.04.1-LTS/_edit#step-2-creating-your-server)
* [Step 3: Installing necessary software](https://github.com/gerardreches/laravel-tools/wiki/How-To-Deploy-a-Laravel-5.7-Application-with-Nginx-on-Ubuntu-18.04.1-LTS/_edit#step-3-installing-necessary-software)
* [Step 4: Setting up your Laravel project on the server](https://github.com/gerardreches/laravel-tools/wiki/How-To-Deploy-a-Laravel-5.7-Application-with-Nginx-on-Ubuntu-18.04.1-LTS/_edit#step-4-setting-up-your-laravel-project-on-the-server)
* [Step 5: Configuring NGINX](https://github.com/gerardreches/laravel-tools/wiki/How-To-Deploy-a-Laravel-5.7-Application-with-Nginx-on-Ubuntu-18.04.1-LTS/_edit#step-5-configuring-nginx)

# Step 1: Starting with DigitalOcean

Sign up or log in to [DigitalOcean](https://www.digitalocean.com/). I recommend to search for offers and discounts before creating your accounts, so you can get extra credit.

Once you are logged in, go to _Account > Security_, look for the **SSH keys** section and click the **Add SSH Key** button. You will have to fill up the first input with your own SSH key.

![Add SSH Key fields](https://github.com/gerardreches/laravel-tools/blob/master/DigitalOcean-adding-ssh-key.JPG)

## Get your SSH key

In Windows, you can find your SSH key in `C:\Users\your_user\.ssh\id_rsa.pub`. Google for it if you are using Linux or Mac.

If you don't have that file yet, you can generate it via command line interface:

```shell
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

This command will ask you to enter a filename and a passphrase. Just press enter when it asks you for the filename to leave it with the default value. You can also just press enter for the passphrases, but it's not recommended for security purposes. You can find more info in this [Github Help article](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#generating-a-new-ssh-key).

## Upload your SSH keys

Copy the content of your own SSH key to its correspondent field on the form. In the **name** field, put something to identify your current computer, for example _laptop_ or _gaming-pc_.

Repeat the process for each computer from where you want to have access to your DigitalOcean server terminal.

# Step 2: Creating your server

Now we are ready to start creating our (VPS) in DigitalOcean.

## Creating a project

Inside your DigitalOcean control panel, go to `PROJECTS > New Project` and fill the form. 

## Create a Droplet

Inside your project, press the **Get Started with a Droplet** button.

Alternatively, press the **Create** button at the top right corner of the control panel and select **Droplets**.

### Choose an image

![Select LEMP on 18.04](https://github.com/gerardreches/laravel-tools/blob/master/ubuntu-lemp-image.JPG)

This will save you the time required to install Linux, NGINX, MySQL and PHP.

***

### Choose a size
Up to you. I've chosen the cheapest one ($5/mo).

***

### Add backups
If you want automatic backups of your server. If enabled, costs an extra 20% of the Droplet price.

***

### Add block storage
Up to you. I didn't used it.

***

### Choose a datacenter region
Depending on your main audience. Select the nearest one.

***

### Select additional options
Up to you. All of them were unchecked in my case.

***

### Add your SSH keys
This is important to avoid future headaches. If you completed the Step 1 of this tutorial, your devices will appear here. Just check those that you want to have access to the server.

***

### Choose a hostname
Set a name for your server. I typed "Laravel-Server".

***

### Select project
If you have created just one project, it will be already selected. If not, you must already know which one to select.

***

That's all. Press the "Create" button. You will be redirected to the project page and you will see a progress bar of the Droplet installation. Continue reading while it completes its installation.

# Step 3: Installing necessary software

We are going to need some software and packages to have our Laravel application up and running.

First of all, let's see what do we already have by default with the Droplet installation.

## Installed software

Our **LEMP on 18.04** installation comes out of the box with:

* Ubuntu 18.04.1 LTS
* Nginx >= 1.14.0
* MySQL >= 14.14
* PHP >= 7.2.10
* Git >= 2.17.1

## Laravel Server Requirements

Let's check if our server satisfies the **Laravel Server Requirements** [listed on its documentation](https://laravel.com/docs/5.7/installation#installation):

| Requirement             	| Status            	|
|-------------------------	|-------------------	|
| PHP >= 7.1.3            	| Already installed 	|
| OpenSSL PHP Extension   	| Already installed 	|
| PDO PHP Extension       	| Already installed 	|
| Mbstring PHP Extension  	| Not installed     	|
| Tokenizer PHP Extension 	| Already installed 	|
| XML PHP Extension       	| Not installed     	|
| Ctype PHP Extension     	| Already installed 	|
| JSON PHP Extension      	| Already installed 	|
| BCMath PHP Extension    	| Not installed     	|

We are missing the Mbstring, XML and BCMath PHP Extensions, so we will need to install them.

## Log into your server as root

Open your terminal and access to your Droplet as the default `root` user:

```shell
ssh root@your.droplet.IP.address
```

If you already have a domain pointing to your Droplet (which we have not explained in this tutorial), you can also access the server using the domain name instead of the server IP:

```shell
ssh root@example.com
```

If you have never done it before and you need more information, check this article: [How to Connect to Droplets with SSH](https://www.digitalocean.com/docs/droplets/how-to/connect-with-ssh/).

## Install missing PHP Extensions

Once you are logged into the server, we are going to install the missing PHP Extensions required by Laravel and some other utils that we will probably need.

First we will run this command to update (not upgrade) our packages list information.

```shell
sudo apt-get update
```

> **NOTE:** I know, `sudo` is not required if we are already using the `root` user, but we will be using it in the following commands just in case that you are trying to follow the instructions using a different user than `root`.

Now we are going to install the three missing PHP Extensions required by Laravel:

```shell
sudo apt-get install -y php-mbstring php-xml php-bcmath
```

> **NOTE:** About the `-y` flag, it's just to avoid having to manually answer "yes" to each installation prompt.

Here are some other packages that you will need in order to set up NGINX, plus some PHP Extensions for image manipulation (_GD Graphics Library_) and different databases (_MySQL_, _PostgreSQL_, and _SQLite_). Install them now:

```shell
sudo apt-get install -y php-cli php-gd php-pgsql php-sqlite3
```

And the next ones, dedicated to File Compression tasks, should be installed before the next step:

```shell
sudo apt-get install -y zip unzip php-zip
```

## Install Composer

As you probably already know, we are going to need [Composer](https://getcomposer.org/) to install our project PHP dependencies.

I propose you two different methods to install Composer. I recommend the first one if you want a fast and simple installation, and the second one if you want the latest Composer version available. Personally, I used the first method. **Don't use both methods**.

### Method 1

Install it via `apt-get`. Easy peasy!

```shell
sudo apt-get install -y composer
```

> **NOTE:** At the time I wrote this tutorial the installed version from `apt-get` was `composer 1.6.3`, while Method 2 installed `composer 1.8.0`.

### Method 2
Follow **only** the _Step 2 — Downloading and Installing Composer_ from this [How To Install and Use Composer on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-18-04#step-2-%E2%80%94-downloading-and-installing-composer) tutorial from DigitalOcean.

# Step 4: Setting up your Laravel project on the server

> **PREREQUISITES:** For this step, I assume that you already have your Laravel project in a repository and that you have enough Git knowledge to clone it from a service like [Github](https://github.com/) or [Bitbucket](https://bitbucket.org/).

## Create a database

> **NOTE:** You can skip this subsection if your Laravel application doesn't require any database, but that's an uncommon use case.

From your server `root` user, log into the MySQL command line as its `root` user:

```shell
mysql -u root
```

You will see something like `mysql>` in front of where you type to indicate that you are using the MySQL command line.

Start by creating a new database. You should replace `example_db` with the name you want for your project database. Just make sure to remember it because you'll need it when configuring the Laravel `.env` file.

```sql
CREATE DATABASE example_db DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
```

To avoid using `root` credentials later, create a new user that will have permissions over this database. Again, remember to replace `example_db` with the database name you have chosen in the last command, and also replace 'example_user' and `example_password` with your preferred ones, make sure to use a strong and secure password. You must remember these 3 values for later.

```sql
GRANT ALL ON example_db.* TO 'example_user'@'localhost' IDENTIFIED BY 'example_password';
```

Notify the changes to the MySQL server:

```sql
FLUSH PRIVILEGES;
```

And exit the MySQL command line typing:

```sql
EXIT;
```

## Clone your repository

> **NOTE:** Your project folders should be placed under `/var/www/` in your server.

Now it's time to clone your repository. You should already know from where you can obtain your `repository_URL`, also remember to replace `example` with the directory name you want for your project.

```shell
git clone repository_URL /var/www/example
```

Remember the directory name that you have chosen, you will need it in the next steps.

## Set up the `.env` file

> **NOTE:** Each Laravel project comes with a `.env.example` file tracked by Git and a `.env` file included in your project `.gitignore` file. Since you have cloned the project from your repository, you must have a `.env.example` file and no `.env` file.

Create a copy of the `.env.example` file while renaming it to `.env`. You **must** replace `example` with the directory name that you have chosen before (do **not** replace the `.env.example` part):

```shell
sudo cp /var/www/example/.env.example /var/www/example/.env
```

Now that we have our new `.env` file, we are going to edit it from the command line interface using the nano editor, but you can use a different editor if you know what you are doing. Again, remember to replace `example` with your directory name.

```shell
sudo nano /var/www/example/.env
```

The file has a lot of _key=value_ pairs, but in this tutorial, we will just care about the ones related to the server configuration.
* `APP_NAME`: Not required for the server configuration, but you change it now to your application name.
* `APP_ENV`: The current environment for the application. Change it to `production` (or to `staging` if that's your use case).
* `APP_DEBUG`: Change it to `false` for production purposes, or leave it as `true` if it's for staging purposes.
* `APP_URL`: The URL to your server IP address or domain name. Don't use `https://` instead of `http://`, because you don't have an SSL certificate installed yet.
* `DB_DATABASE`: The database name you've chosen in the previous database step.
* `DB_USERNAME`: The database username you've chosen in the previous database step.
* `DB_PASSWORD`: The database username password you've chosen in the previous database step.

Here is an example of how these variables would look for this example:

```
APP_NAME=Example
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=http://your.droplet.IP.address

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=example_db
DB_USERNAME=example_user
DB_PASSWORD=example_password

# OTHER KEY-VALUE PAIRS THAT YOU JUST NEED TO EDIT IF YOUR APPLICATION REQUIRES IT.
```

The `APP_KEY` needs to be set with an _artisan_ command, but you have to install the project dependencies before you can use it. We are going to use _Composer_ for that. Once more, remember to replace `example` with your project directory name.

Install your project dependencies:

```shell
composer install -d /var/www/example
```

Then generate a new key for your application:

```shell
php /var/www/example/artisan key:generate
```

At this point, our project should be ready to work. We just need one last step.

# Step 5: Configuring NGINX

We are going to configure NGINX as the last step to deploy your Laravel project, but before that we are going to grant permissions to some project's folders; otherwise your Laravel application could not work as expected.

Both `storage` and `bootstrap/cache` need to be readable, writable and executable by the server. Let's change their ownership to the *www-data* group.

```shell
sudo chgrp -R www-data /var/www/example/storage /var/www/example/bootstrap/cache
```

Then grant all permissions to the group for these folders and their subfolders.

```shell
sudo chmod -R ug+rwx /var/www/example/storage /var/www/example/bootstrap/cache
```

Now, let's return to NGINX configuration. Use the following command to generate a copy of the default NGINX site configuration file at the same time as you rename it with your project or domain name:

```shell
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/example.com
```

Now open the new file to edit it...

```shell
sudo nano /etc/nginx/sites-available/example.com
```

... and replace all its contents with the next code:

```
server {
    listen 80;
    listen [::]:80;
    
    # Replace example with your project directory name
    root /var/www/example/public;

    index index.php index.html index.htm;

    # Replace your.droplet.IP.address with your droplet IP address
    server_name your.droplet.IP.address;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        # You will have to check your PHP version and change the php7.2 part if required.
        fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

Once you are done, exit with `Ctrl + X`, press `Y` to save the changes and then press `ENTER` to confirm the filename.

> **TIP:** You can use `sudo nginx -t` to check if the syntax is correct or if you have a format error in the file.


```shell
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
```

```shell
sudo unlink /etc/nginx/sites-enabled/digitalocean
```

```shell
sudo systemctl stop apache2.service
sudo systemctl restart nginx
```

# Additional and optional steps

## Create a user for daily usage

For your daily usage of the server, it is recommended to **not** use the `root` user. You can follow this [Initial Server Setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04) tutorial to create a new user, skipping _Step 4 — Setting Up a Basic Firewall_ as it's already configured by our `LEMP on 18.04` installation.



