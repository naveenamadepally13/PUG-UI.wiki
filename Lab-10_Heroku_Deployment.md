# Lab 10 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to deploy application on Heroku cloud platform as a service.

### Languages Used:

Javascript, PUG

### Tool Used: 

WebStorm, GitHub

### Framework Used:

Node, Express, Heroku Cli

### Deployment:

We have followed below steps to deploy app on Heroku:

Created an Heroku Account and created a new app in the Heroku

Step 1: Installed Heroku CLI using command npm i -g heroku

Step 2: In the root folder of app, created Procfile and added below line 
web: node index.js

Step 3: Logging into the heroku account by using command 'heroku login' from Terminal

Step 4: Initialized project to git repo using the following command: git init

Step 5: Used command 'heroku create'. This will create a random name for application

Step 6: Used below commands to add all the changes to the Heroku platform.
git add .
git commit -m "First node app deploy"

Step 7: Push the changes to the server
git push heroku master

Step 8: heroku open. This command will open deployed app: https://blooming-beyond-39981.herokuapp.com/

**Conclusion:**

While working on this assignment we learned about PUG template engine.