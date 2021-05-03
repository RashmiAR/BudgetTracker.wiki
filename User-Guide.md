# Step-By-Step Guide
First off, clone this project onto a repository of your own or simply download the latest release version which should contain all of the files of the BudgetTracker. 

## Installation

In order to run this project, you have to install [Meteor](https://www.meteor.com/developers/install). Meteor is a free and open-source isomorphic JavaScript web framework that is utilized in this web application. 

After installing Meteor, cd to where you saved the project's source code and cd into the app/directory of the local copy and install thrid party libraries with: 

`$ meteor npm install`

## Running The Web Application

Once the libraries are installed, you can run the application by invoking the "start" script by:

`$ meteor npm run start`

The first time you run the application, your command line should show something like this as it creates the default data and accounts: 

<img width="806" alt="Screen Shot 2021-05-02 at 3 58 19 PM" src="https://user-images.githubusercontent.com/33890391/116835847-f2e0e580-ab5f-11eb-859d-1fa4475258aa.png">

After, you can go to your localhost pointed to 3000 and the application will be displayed [here](http://localhost:3000/)!

## Using the Application

When you first view the application, you will be met with the BudgetTracker's homepage. From there, you can login or create a new account by clicking on the top right button. 
![Screen Shot 2021-05-02 at 5 51 21 PM](https://user-images.githubusercontent.com/33890391/116839773-427add80-ab6f-11eb-902e-74b00657164f.png)

After creating an account and attempting to log into your account, you will be prompted to enter a OTP code that was sent to the email that you used to sign up. This adds an extra layer of security to your account. 
![Screen Shot 2021-05-02 at 5 55 26 PM](https://user-images.githubusercontent.com/33890391/116839878-9e456680-ab6f-11eb-97e4-197374335e2e.png)

Once you successfully login, you are brought to your budget overview page where you can view your total income and total expenses. There are tabs to add your income and expense as you wish. After you're done adding your finance, BudgetTracker will calculate how much money left you have from your total income on the budget overview page. 

![Screen Shot 2021-05-02 at 6 02 12 PM](https://user-images.githubusercontent.com/33890391/116840164-933f0600-ab70-11eb-9af4-1be1266ac80b.png)


### Disclaimers
This web application is intended for informational, educational, and research purposes only. It is not, and is not intended, for use of professional use or public use. Users should exercise their own independent judgement and risk when using this web application. We are not held accountable on any security vulnerabilities and we do not take any responsibility for anything you do using this application.

### License and Copyright
This web application was able to be completed thanks to Philip Johnson's meteor-application-template-react, a template for application development using Meteor, Semantic UI, and React found on his Github [here](https://github.com/ics-software-engineering/meteor-application-template-react)

This application is also licensed under the MIT License: 

MIT License

Copyright (c) 2019

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
