Pharmacy Management System

A web-based application designed to help pharmacies manage inventory, customers, employees, suppliers, purchases, and sales.
Built using PHP, MySQL, HTML5, CSS3, and JavaScript.

Getting Started
Installation & Setup

Download and Install XAMPP
https://www.apachefriends.org/download.html

Open XAMPP Control Panel → Start Apache & MySQL.

Clone the repository or download the ZIP folder.

Place the folder PHARMACY inside:
C:\xampp\htdocs

Open browser → Go to:
localhost/phpmyadmin

Create a new database named pharmacy.

Import the file pharmacy.sql.

Launch the Application

After importing the database, start the project by visiting:
localhost/PHARMACY/mainpage.php

Admin Login

Username: admin
Password: password


Pharmacist Login
Check the emplogin table in the database.
Example:

Username: varshini
Password: pass7

About the Project
Introduction

Pharmacia is a Pharmacy Management System that simplifies the management of medicine stock, suppliers, employees, customers, purchases, and sales.
It increases efficiency, reduces manual errors, and provides faster searching and better security.

The system ensures:

Faster access to drug availability

Automated record maintenance

Easy tracking of sales & stock

Reliable and secure storage of all data

Objectives

Simple and user-friendly interface

Automates manual tasks

Fast search functionality

Efficient use of time and resources

Generates alerts & reports (sales, stock, expiry, etc.)

Users of the System
1. Admin

Capabilities:

Manage medicines/drugs

Manage suppliers

Manage stock purchases

Manage employees

Manage customers

Track sales

Generate reports

Admin Login Page
<img src="https://github.com/Varshini-E/Pharmacy-Management-System/blob/master/Screenshots/admin-login.png">
Admin Dashboard
<img src="https://github.com/Varshini-E/Pharmacy-Management-System/blob/master/Screenshots/admin-mainpage.png">
2. Pharmacist

Capabilities:

View medicine inventory

View limited customer information

Add new customers

Make sales & record sale details

Pharmacist Login Page
<img src="https://github.com/Varshini-E/Pharmacy-Management-System/blob/master/Screenshots/pharmacist-login.png">
Pharmacist Dashboard
<img src="https://github.com/Varshini-E/Pharmacy-Management-System/blob/master/Screenshots/pharmacist-mainpage.png">
More Screenshots

Explore all screenshots here:
📁 Screenshots Folder: Screenshots/

Database Architecture
Tables Overview
MEDS

Contains all medicine details (type, quantity, price).

SUPPLIERS

Contains supplier information.

PURCHASE

Details of stock purchases, including order details, manufacturing & expiry dates.

EMPLOYEES

All employee records including Admin, Managers, Pharmacists.

CUSTOMERS

Customer details for faster sales processing.

SALES

Tracks each sale — invoice number, customer ID, employee ID, amount, date/time.

SALES_ITEMS

Details of medicines sold in each sale (medicine ID, quantity, cost).

ADMIN

Admin login information.

EMPLOGIN

Login details for pharmacists and managers.

ER Diagram
<img src="https://github.com/Varshini-E/Pharmacy-Management-System/blob/master/ER_Diagram.png">
Relational Database Model
<img src="https://github.com/Varshini-E/Pharmacy-Management-System/blob/master/RelationalModel.png">
Additional Information

Review triggers, procedures, and functions for deeper understanding.

New employee login details must be added via the database.

Admin login details can ONLY be changed via the database.

For significant updates, please open an issue in the repository.