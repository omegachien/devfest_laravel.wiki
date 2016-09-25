## Server & IDE setting up ##
Due to time constraint, we wouldn't be setting up a server or virtual box to be ran on our local machine, instead we will be using an online IDE with Apache / MySQL installed. 

- **Head over to [Cloud9](http://c9.io/) and register an account.**

![Create new work space](http://i.imgu.com/PP59qbI.png)


***

- **Upgrade PHP to version 5.6.x**

    `sudo add-apt-repository ppa:ondrej/php`

    `sudo apt-get update`

    `sudo apt-get install libapache2-mod-php5.6`

    `sudo a2dismod php5`

    `sudo a2enmod php5.6`

    `sudo add-apt-repository ppa:ondrej/php5-compat`

    `sudo apt-get update`

    `sudo apt-get dist-upgrade`


- **Get Laravel framework and code required for the code lab**

Execute `git clone https://github.com/omegachien/devfest_laravel.git laravel`

    omegachien:~/workspace $ git clone https://github.com/omegachien/devfest_laravel.git laravel
    Cloning into 'laravel'...
    remote: Counting objects: 355, done.
    remote: Compressing objects: 100% (238/238), done.
    remote: Total 355 (delta 154), reused 287 (delta 86), pack-reused 0
    Receiving objects: 100% (355/355), 2.38 MiB | 1.49 MiB/s, done.  
    Resolving deltas: 100% (154/154), done.
    Checking connectivity... done.

- **Composer**

Execute `composer install`

- **Show hidden files**

`Click Cloud9 on the top left -> Preference -> User settings -> Tree & Navigate -> Remove . in Hidden File Pattern`

- **Rename .env.sample file**

    Rename .env.sample to .env and type `php artisan key:generate`