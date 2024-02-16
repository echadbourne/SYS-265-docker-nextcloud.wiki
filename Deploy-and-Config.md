To start with I needed to have docker and docker-compose already installed. I was using Ubuntu 22.04 and I used these tutorials to do so:
 - https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04
 - https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04

Then I referenced these two example builds for the code to go in the .yaml file:
 - https://github.com/docker/awesome-compose/tree/master/wordpress-mysql
 - https://github.com/docker/awesome-compose/tree/master/nextcloud-postgres

I then changed the Nextcloud config to work with MySQL, set the default username and password, and changed the port to run from 8080 instead of 80, because I want to be able to run my Wordpress from 80 at the same time if possible.

At this point I had a complete.yaml file, so now I was able to clone my own git repository with `git clone https://echadbourne/SYS-265-docker-nextcloud` and run the command `docker compose up -d` to start running it in the background.

From there I was able to access the Nextcloud login page by going to http://[hostname]:8008 and create an admin account, then I logged in with the default credentials and changed them in the application under user settings.

<img width="724" alt="Screenshot 2024-02-16 at 10 34 45 AM" src="https://github.com/echadbourne/SYS-265-docker-nextcloud/assets/122904467/1b41dfcc-53ee-479b-858c-e8a272cbc43f">

> This is what it looked like after I finished customizing my user