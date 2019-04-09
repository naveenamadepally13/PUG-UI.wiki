# Lab 9 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to use PUG template engine to generate Server side HTML and also store data in cookies.

### Languages Used:

Javascript, PUG

### Tool Used: 

WebStorm, GitHub

### Framework Used:

Node, Express

### Introduction:

The APP will ask user to login and once login is successful, users details will be saved in cookie. User will be redirected to home page where he can save 3 image urls. Image urls will be saved in cookies and images will be fetched from cookie and will be displayed on the same home page.

### Design/Implementation:

**Develop APP using Express framework:**

In order to develop APP we have followed below steps:
1. Verifies Node JS installation by checking version using command: **npm -v**
2. Created new PUG-UI directory by using command: **npm init**. This will create package.json and package-lock.json
3. Installed Express : **npm install express --save**. This dependency will be added in package
4. Created JS file **index.js**. Index.js is the entry point for APP.
5. Installed PUG: **npm install express --save**.
6. Created views folder to store pug templates.
7. Created static folder to store css and js files.

**UI Design:**
Login Page (index.pug):
Login page have two text boxes to enter email address and password of user. once user click on Sign In button, user's email address and password will be stored in cookies and user will be redirected to home page.

Home Page (home.pug):
Home page will allow user to save 3 image urls. Once user clicks on Submit button, urls will be stored in cookies and images will be again fetched from cookies and will be displayed on same page.

**JavaScript Code:**
**Index.js:**



**Input:**


**Output:**


**Validation:**


**Contribution**

**Naveena Madepally -17**

1.Setup the project repository.

2.Implemented Update, delete and log methods

3.Documentation.

**Neha Navgale - 19**

1.Setup the APP and basic installations.

2.Implemented add, read and list methods.

3.Documentation

**Conclusion:**

While working on this assignment we learned about PUG, nodeJs, express