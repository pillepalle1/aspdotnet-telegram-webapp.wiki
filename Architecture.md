# Project architecture

## Nginx 

Nginx acts as a reverse proxy, forwarding ACME challenges to _certbot_ and all
remaining traffic to the webapp. It handles SSL, hence requires the certbot to
obtain certificates before it can start.

## Certbot

Manages certificates from letsencrypt for the host the setup is running on.

## ASP.NET Core Webapp

Receives and handles bot updates via webhook from Telegram servers. Manages
user accounts and provides main functionality.

## PostgreSQL

Acts as a store for the Webapp.

## Special files and directories

The file `.env` contains all system configuration and the folder `.vol` contains
the database and certificate store.
