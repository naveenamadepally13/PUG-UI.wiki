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

**Step 1**: Created an Heroku Account and created a new app in the Heroku

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/heroku_app1.png)

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/heroku_app.png)

**Step 2**: Installed Heroku CLI using command **npm i -g heroku**

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/heroku_install.png)

**Step 3**: In the root folder of app, created Procfile and added below line 
**web: node index.js**

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/procfile.png)

**Step 4**: Logging into the heroku account by using command '**heroku login**' from Terminal

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/login_cmd.png)

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/logged_in.png)

**Step 5**: Initialized project to git repo using the following command: **git init**

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/heroku_git.png)

**Step 6**: Used command '**heroku create**'. This will create a random name for application

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/heroku_git.png)

**Step 7**: Used below commands to add all the changes to the Heroku platform.
**git add .**
**git commit -m "First node app deploy"**

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/git_push.png)

**Step 8**: Push the changes to the server
**git push heroku master**

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/git_push.png)

**Step 9**: Used **heroku open**. This command will open deployed app: https://blooming-beyond-39981.herokuapp.com/

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/open_cmd.png)

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/deployed%20app.png)

**Output:**

**Login Page:**

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/login_page.png)

**Home page:**

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Lab-10_Screenshots/home_page.png)

**Conclusion:**

While working on this assignment we learned deployment process on cloud platform