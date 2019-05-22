# Setup

## Google OAuth App

In order to run this app you must create a new project at [Google Developers Console](http://console.developers.google.com)

## Credentials

After creating a new project, go under Credentials and pick the project you just created.
Click edit and set up your authorized redirect URI. You should use xip.io for your "public domain"
as localhost, ip address nor services such as ngrok work with it. Your xip.io address should look something like
https://xxx.xxx.xxx.xx.xip.io:5000/gCallback. Remember to also set xip.io as an authorized domain under Credentials -> OAuth consent screen.

