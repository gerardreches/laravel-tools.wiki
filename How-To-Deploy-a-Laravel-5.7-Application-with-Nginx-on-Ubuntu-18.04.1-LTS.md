# Step 1: DigitalOcean

Sign up or log in to [DigitalOcean](https://www.digitalocean.com/). I recommend to search for offers and discounts before creating your accounts, so you can get extra credit.

Once you are logged in, go to _Account > Security_, look for the **SSH keys** section and click the **Add SSH Key** button. You will have to fill up the first input with your own SSH key.

![Add SSH Key fields](https://github.com/gerardreches/laravel-tools/blob/master/DigitalOcean-adding-ssh-key.JPG)

## Getting your SSH key

In Windows, you can find your SSH key in `C:\Users\your_user\.ssh\id_rsa.pub`.

If you don't have that file yet, you can generate it via command line interface:

```console
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

This command will ask you to enter a filename and a passphrase. Just press enter when it asks you for the filename to leave it with the default value. You can also just press enter for the passphrases, but it's not recommended for security purposes. You can find more info in this [Github Help article](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#generating-a-new-ssh-key).

## Uploading your SSH keys

Copy the content of your own SSH key to its correspondent field on the form. In the **name** field, put something to identify your current computer, for example _laptop_ or _gaming-pc_.

Repeat the process for each computer from where you want to have access to your DigitalOcean server terminal.

# Step 2: Create your server

## Creating your Droplet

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
This is important to avoid future headaches. If you completed the Step 1 of this guide, your devices will appear here. Just check those that you want to have access to the server.

***

### Choose a hostname
Set a name for your server. I typed "Laravel-Server".

***

### Select project
If you have created just one project, it will be already selected. If not, you must already know which one to select.

***

That's all. Press the "Create" button. You will be redirected to the project page and you will see a progress bar of the Droplet installation. Continue reading while it completes its installation.

## Installed software

Now you have an
* Ubuntu 18.04.1 LTS
* Nginx >= 1.14.0
* MySQL >= 14.14
* PHP >= 7.2.10
* Git >= 2.17.1

Let's check if we satisfied the Laravel Server Requirements:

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

We are missing the Mbstring, XML and BCMath PHP Extensions


Initial Server Setup
https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04

Install composer (Step 1 and 2)
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-18-04

