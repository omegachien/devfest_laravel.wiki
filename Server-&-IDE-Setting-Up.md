## Server & IDE setting up ##
Due to time constraint, we wouldn't be setting up a server or virtual box to be ran on our local machine, instead we will be using an online IDE with Apache / MySQL installed. 

1 - **Head over to [Cloud9](http://c9.io/) and register an account.**

![Create new work space](http://i.imgur.com/PP59qbI.png)


***

2 - **Upgrade PHP to version 5.6.x**

    `sudo add-apt-repository ppa:ondrej/php`

    `sudo apt-get update`

    `sudo apt-get install libapache2-mod-php5.6`

    `sudo a2dismod php5`

    `sudo a2enmod php5.6`

    `sudo add-apt-repository ppa:ondrej/php5-compat`

    `sudo apt-get update`

    `sudo apt-get dist-upgrade`


3 - **Get Laravel framework and code required for the code lab**

Execute `git clone https://github.com/omegachien/devfest_laravel.git laravel`

    omegachien:~/workspace $ git clone https://github.com/omegachien/devfest_laravel.git laravel
    Cloning into 'laravel'...
    remote: Counting objects: 355, done.
    remote: Compressing objects: 100% (238/238), done.
    remote: Total 355 (delta 154), reused 287 (delta 86), pack-reused 0
    Receiving objects: 100% (355/355), 2.38 MiB | 1.49 MiB/s, done.  
    Resolving deltas: 100% (154/154), done.
    Checking connectivity... done.

4 - **Composer**

Execute `composer install`

5 - **Show hidden files**

![show hidden files](http://i.stack.imgur.com/2XnHP.png)

6 - **Rename .env.sample file**

   Rename .env.sample to .env
    
7 - **App Key Generation**

Execute `php artisan key:generate`

8 - **Booting up Apache**

You will have to modify the Apache config file in order to point to the correct Laravel folder.

Execute `sudo nano /etc/apache2/sites-enabled/001-cloud9.conf`

Change the highlighted line to as screenshot below, hit `Ctrl+O` and `ENTER` to save it and `Ctrl+x` to exit.

![Edit the line](http://i.imgur.com/enh6OaO.png)


After editing the config file, click on `+` and choose `New Run Configuration`.

Click on `...` and select `Apache httpd`, and click `Run`

![Boot up Apache](http://i.imgur.com/mEkuf5B.png)

![Boot up Apache](http://i.imgur.com/jSAd8XL.png)

9 - **We are about to get started**

Click on the link in the terminal after you launched Apache. If you manage to see this place, give yourself a pat on the head, we're done with the environment setup!
![Laravel landing page](http://i.imgur.com/hOAPaMK.png)