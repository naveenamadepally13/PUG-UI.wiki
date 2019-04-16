# Lab 9 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to use PUG template engine to generate server side HTML and also store data in cookies.

### Languages Used:

Javascript, PUG

### Tool Used: 

WebStorm, GitHub

### Framework Used:

Node, Express

### Introduction:

The APP will ask user to login and once login is successful, users details will be saved in cookies and will be redirected to home page. Home page will have a feature to add Address which will be saved in cookies against the user's email address. User will have the option to Get Cookies by clicking on link. Cookies will be displayed on page.

### Design/Implementation:

**Develop APP using Express framework:**

In order to develop APP we have followed below steps:
1. Verifies Node JS installation by checking version using command: **npm -v**
2. Created new PUG-UI directory by using command: **npm init**. This will create package.json and package-lock.json
3. Installed Express : **npm install express --save**. This dependency will be added in package
4. Created JS file **index.js**. Index.js is the entry point for APP.
5. Installed PUG: **npm install express --save**.
6. Created **views** folder to store pug templates.
7. Created **public** folder to store css and js files.

**UI Design:**

**Login Page (index.pug):**

Login page is created using PUG template engine. This will generate the html in server side and send the html page to client when requested. Login page have two text boxes to enter email address and password of user. Once user click on Sign In button, user's email address and password will be stored in cookies and user will be redirected to home page.

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Screenshots/login_page.png)

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Screenshots/index_pug.png)

**Home Page (home.pug):**

Home page is created using PUG template engine. Home page will allow user to save address. Once user clicks on Submit button, address will be stored in cookies and can be retrieved by clicking on Get Cookies link. 

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Screenshots/home.png)

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Screenshots/home_pug.png)

All css classes are written inside public/css/styles.css file.

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Screenshots/styles_css.png)

**JavaScript Code:**

**Index.js:**

This is the entry file for performing get/post operations. Port number set is 7000. Once we hit http://localhost:7000/, index.pug file will be rendered as the default html page. This file also contains post methods to store user's details and address in cookies.

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Screenshots/index_js.png)

**Home.js:**

This file will be loaded with home page and contains method to make AJAX request and pass user's details and address to server and set the cookie.

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Screenshots/home_js.png)

**Input:**

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Screenshots/input.png)

**Output:**

![](https://github.com/naveenamadepally13/PUG-UI/blob/master/Screenshots/output.png)

**Contribution**

**Naveena Madepally -17**

1.Setup the project repository.

2.Implemented methods to set and fetch cookies

3.Developed Home page 

4.Documentation.

**Neha Navgale - 19**

1.Setup the APP and basic installations.

2.Implemented logic to pass user's details between pages

3.Developed Login (Index) page

4.Documentation

**Conclusion:**

While working on this assignment we learned about PUG template engine.