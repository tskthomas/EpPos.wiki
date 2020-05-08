Welcome to EpPOS!

EpPOS is a simple POS system that runs on a web server and then allows you to take orders on any device!

This Wiki should provide you with all information you need to get going and use EpPOS or even develop on it!

You can use the links on the right hand side to get where you want to go, or go straight to Getting started

# Getting Started Docker
EpPos fully supports Docker for deployments.
We ship with docker-compose files ready to deploy and serve requests (no proxy necessary)
More details for geeks underneath the instructions.

## Setup
Make sure you have Docker and Docker-compose installed.
For quick and easy deployment on port 80, we have a management script, this needs Make.
You can simply run `make setup` and it will ask you for a superuser username, email and password and run EpPos as a daemon (service) in the background. Run `make down` to stop it.

If you don't want to run my script, are not on Linux or Mac OS, or want to run the production config (on port 80, no SSL), you can run `docker-compose -f docker-compose-prod.yml up -d --build` to build the images and run them.
`docker-compose -f docker-compose-prod.yml down` shuts them down. You can create a superuser by running `docker-compose -f docker-compose-prod.yml run web python manage.py createsuperuser`, this will prompt for username, email and password.

## Info for geeks
EpPos runs two containers, one "web" that runs `gunicorn` to serve our app, and one "nginx" that runs `nginx` to proxy in front of `gunicorn` and serve our static files. The prod config simply binds to port 80 rather than 8001.

So, you have your EpPOS instance up and running and you are logged in. What now?

# The Admin page
Click on the *Admin* link in the black top bar of EpPOS. If you are on mobile, the link is in the hamburger menu.

![A screenshot of the admin start page](https://stefpletinck.be/img/eppos_admin_home.png)
This is what you should see.

In the top bar, you can see options to change your own password, go back to the main POS section, or log out completely.
Below that, you have two sections, _Authentication and Authorization_ and _POS_.

## Authentication and Authorization
In this section, you can add and modify Users and Groups. You can give Users certain permissions from a list, or add a Group with some permissions and add Users to that group. All permissions that start with `pos|` are required to make a user able to actually handle orders.

## POS
This section allows you to do one of three things:
- View and edit your current theoretical amount of cash, under `Cashs`
- View, add and edit your Products
- View (and if you know what you are doing, add and edit) your past and current Orders

Since this is your first time running, you can add your products by clicking the plus sign next to `Products`.
When you are done, you might consider adding another user. It is not necessary though.

Alright, you are ready. Click the `View Site` link to go back to the order interface!