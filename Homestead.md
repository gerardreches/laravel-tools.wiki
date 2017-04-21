
# Homestead.yaml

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