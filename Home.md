# Welcome to the SwagLabs wiki

## Introduction
This project is created as final exam for QA and testing course. The main goal was to write test scenarios which test SwagLabs web page with automation tools. With Selenium, TestNg and Java are covered below mentioned scenarios.


## Coverage
<ul style="list-style: none; margin: 0.3em 0px 0px 1.6em; padding: 0px; color: rgb(32, 33, 34); font-family: sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="margin-bottom: 0.1em;">Below are listed automated test scenarios:</li></ul>


TC #|TC name | Test steps | Expected result
-- | -- | -- | --
1.| Log In with empty username field | 1. Go to https://www.saucedemo.com/ <br />2. Do not fill up Userneme field (Leave it blank) <br />3. Enter valid Password "secret_sauce" <br />4. Click on LogIn Button | User is not Logged In. <br /> Error Message appears with text: "Epic sadface: Username is required"
2.| LogIn with valid credentials| 1. Go to https://www.saucedemo.com/ <br />2. Enter valid Username "standard_user" <br />3. Enter valid Password "secret_sauce" <br />4. Click on LogIn Button | User is Logged In <br />Home Page is displayed
3.| Log Out | 1. User is already Logged In <br />2. Click on Menu Button  <br />3. Click on "LogOut" | User is Logged Out and returned to LogIn Screen | 4.| PLP Sorting Low to High |1. User is already Logged In <br />2. User is on Home Page <br />3. Click on "Product sort container" button <br />4. In Dropdown menu select "Name (Z to A)"| Products are listed and rearranged by alphabet Z to A method.
5.| CheckOut | 1. User is already Logged In <br />2. User is on PLP page<br />3. Click on "Add to cart" button on "Sauce Labs Backpack" product <br />4. Click on "Shopping Cart" button <br />5. Click on "Checkout" button <br />6. Enter valid "First Name" (Aleksandar) <br />7. Enter valid "Last Name" (Jovanovic) <br />8. Enter valid "Postal Code" (11000) <br />9. Click on "Checkout" button <br />10. Click on "Finish" button | User successfully bought product.<br />Message "THANK YOU FOR YOUR ORDER" should appear |

## Reports
![Report](https://user-images.githubusercontent.com/119745521/205503541-e87aea60-c062-462e-98bb-1f6ec87e5832.png)
<br />
[TestLodge_ SauceDemo - SwagLabTestRun (11_15_2022 4_16_11 AM).pdf]
(https://github.com/SaleYo/SwagLabs/files/10148771/TestLodge_.SauceDemo.-.SwagLabTestRun.11_15_2022.4_16_11.AM.pdf)







