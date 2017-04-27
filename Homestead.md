1. [Introduction](#introduction)
2. [Installing Homestead](#installing-homestead)
    + [Required software](#required-software)
    + [Download Laravel Homestead](#download-laravel-homestead)
3. [Setting up your projects](#setting-up-your-projects)
    + [Homestead.yaml](#homesteadyaml)
3. [Make your homestead environment more comfortable](#make-your-homestead-environment-more-comfortable)
    + [Daily usage](#daily-usage)
    + [Prettier Homestead console](#prettier-homestead-console)


# Introduction

You can start using Homestead right now without knowing what it is simply following the [Laravel Homestead documentation](https://laravel.com/docs/homestead), but if you have some issue while using it (and you will have it at some moment) the fact of understand what is it and how it works can make the difference between being frustrated for several days or solving the issue in some minutes.

> Laravel Homestead is an official, pre-packaged Vagrant box that provides you a wonderful development environment without requiring you to install PHP, a web server, and any other server software on your local machine. No more worrying about messing up your operating system! Vagrant boxes are completely disposable. If something goes wrong, you can destroy and re-create the box in minutes!

That's the official description for Homestead, but if you don't have any knowledge of vagrant and virtual machines you probably know the same as before reading it. _So..._

### _... what is Laravel Homestead? ..._

**Laravel Homestead is a Virtual Machine** (VM) designed as a development environment for Laravel.

### _... what is a Virtual Machine? ..._

A Virtual Machine is another instance of an Operating System (OS) living in your own OS: **another computer inside your computer**. An Ubuntu (Linux) machine in this case.

### _... and why do I have to use it? ..._

You haven't :)

### _wait... what have you said?_

You are not forced to use Homestead to develop with Laravel, there are other options, like XAMPP or MAMP as well as others.

### _but ..._

But I recommend you to use Homestead, especially if you are a maniac like me when it comes to install a lot stuff in your machine, messing up your perfectly organized directories structure. (I'm not crazy, I swear. Wait... is that an empty folder of an already uninstalled software? I'm going to throw myself out that window.)

While developing with Laravel, **you will need software like PHP, Composer, MySQL and Node**. You will have to install an set up all of these in your own computer. But if you are using Homestead you already have all of these, and at any time you can delete it without leaving any trash, keeping your computer as the first day.

Here is a list of all the included software in Laravel Homestead:

+ Ubuntu 16.04
+ Git
+ PHP 7.1
+ Nginx
+ MySQL
+ MariaDB
+ Sqlite3
+ Postgres
+ Composer
+ Node (With Yarn, Bower, Grunt, and Gulp)
+ Redis
+ Memcached
+ Beanstalkd
+ Mailhog
+ ngrok

Isn't that enough to convince you? Here are some other advantages:

You will have the same development environment between computers and between coworkers. So it's difficult to have problems like:

> _"This works on my computer, you must have your environment misconfigured."_

Furthermore, Homestead isn't only a development environment for Laravel, **you can use it for WordPress development or JavaScript development** too.

Another goodness is that you can develop simulating a real domain, not the creepy `http://localhost`.

# Installing Homestead

The installation process of Homestead is fully detailed [in the docs](https://laravel.com/docs/5.4/homestead#installation-and-setup), but here I will try to summarize it in a more understandable way.

## Required Software

[Vagrant](https://www.vagrantup.com/) allows you to download and manage preconfigured virtual machines (we will call these **vagrant boxes**), its function is the same as composer or npm, but for virtual machines. Laravel Homestead is one of these vagrant boxes. To create a new VM, vagrant also needs a VM provider. There are a few VM providers: VirtualBox, VMWare and Parallels. We will be using [VirtualBox](https://www.virtualbox.org/) because it's free and requires less stuff (the others also needs a vagrant plugin).

So, install these software in your machine:
+ Vagrant ([download page](https://www.vagrantup.com/downloads.html))
+ VirtualBox ([download page](https://www.virtualbox.org/wiki/Downloads), link in _VirtualBox 5.1.20 platform packages_ section)

After installation you will need to restart your computer.

Also I like to have [Git](https://git-scm.com/) installed on my computer, we will need them later. [download page](https://git-scm.com/downloads)

## Download Laravel Homestead

First we have to download the vagrant box for Laravel Homestead. Open your Git Bash console (installed with Git) and run this command:
```
vagrant box add laravel/homestead
```

# Setting up your projects

## Homestead.yaml

```
folders:
    - map: ~/Repositories/phpMyAdmin
      to: /home/vagrant/phpMyAdmin

    - map: ~/Repositories/Laravel
      to: /home/vagrant/Laravel

    - map: ~/Repositories/Vue
      to: /home/vagrant/Vue

    - map: ~/Repositories/Wordpress
      to: /home/vagrant/Wordpress

sites:
    - map: phpmyadmin.app
      to: /home/vagrant/phpMyAdmin

    - map: laravel-example.dev
      to: /home/vagrant/Laravel/example/public

    - map: vue-example.dev
      to: /home/vagrant/Vue/example/public

    - map: wordpress-example.dev
      to: /home/vagrant/Wordpress/example
```

# Make your homestead environment more comfortable

## Daily usage

Open Sublime Text and save a new file named `.bashrc` in `~/` (the path ends up being `~/.bashrc`) with the following content:
```
function homestead() {
    ( cd ~/Homestead && vagrant $* )
}
```

## Prettier Homestead console

```sh
# Enter to you homestead console
homestead ssh

# Install Zsh
sudo apt install zsh

# Install Oh My Zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

vim ~/.zshrc

# Press I to enter to INSERT mode, and change ZSH_THEME value to "steeef"
ZSH_THEME="steeef"
# Press ESC, type :wq, press ENTER

# Exit from homestead console and enter again
exit
exit
homestead ssh

# Now you should see the new theme
```