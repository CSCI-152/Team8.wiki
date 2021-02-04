# MyCar

## 1. Introduction

### **1.1 Purpose**
This is a mobile application that will help patients schedule their appointments with doctors online. This platform is for patients who are unable to see their doctor in person to schedule their appointments. 

### **1.2 Scope**


Three different user types can access the software:

* Client (patient)
* Doctor
* App Admin

### **1.3 Overview**

This document will go over the MyCar and its functions. In the second section, the document will go over the functionality of the application. It will tell of the design that the application will take and how it works. The third section, will further explains the functions of the application and list the non-functional requirements. 

## 2 Description

### **2.1 Application Components**

![](https://github.com/CSCI-150-LAB/Team8Repo/blob/master/150_project_components_01.jpg)

### **2.1.1 Client, Doctor, and Admin**

The client, doctor, and admin are the users that interact with the server. Interacting with the server will be how the user get most of the information and data. 

### **2.1.2 Client**



### **2.1.3 Doctor**



### **2.1.4 App Admin**



### **2.1.5 Server**

The server is driven by Google, and all authentication read/write traffic utilizes it through the means of their Firebase platform.

### **2.1.6 Remote Database**

This project uses Google's Firebase database, which is a platform designed for mobile applications such as MyCar using an Android OS and is classified as a BaaS (Backend-as-a-Service).

### **2.1.7 Local Database**

MyCar utilizes a local database for reading and writing data for the vehicle information. The local database stores data in the form of strings and integers, and is accessed by both the client and dealership login types.

## 3 Requirements

### 3.1 External Interface Requirements

### **3.1.1 Client UI Requirements Overview**

* Login
* Registration
* Dashboard
* Settings
* Search
* Reservation
* Calendar
* Contact Us
* About Us

### **3.1.2 Doctor UI Requirements Overview**

* Login
* Registration
* Dashboard
* Patient Chart
* Medications
* Appointment Page 

### **3.1.3 Administrator UI Requirements Overview**

* Login
* Account Search
* Modify Bill 

### **3.1.4 Shared UI Elements**

**Login Screen** --- _ID_: Login
> * Function: Allows the user to login to the app. 
> * Dependencies: None

**Registration Screen** --- _ID_: Register
>> * Function: Allows the user to register an account to use the app. 
>> * Dependencies: Login

### **3.1.5 Client UI Elements**

**Client Dashboard** --- _ID_: C-Dashboard
> * Function: A landing page after login. Hosts a number of features the client can use to do various tasks. 
> * Dependencies: Login

**Search Vehicles** --- _ID_: Search
>> * Function: Searches for doctor based on a number of filters customized by the user. 
>> * Dependencies: C-Dashboard

**Select Vehicle** --- _ID_: Reservation
>>> * Function: Allows the user to reserve appointment based on their search criteria on the Search page. 
>>> * Dependencies: Search

**Shopping Cart** --- _ID_: Calendar
>>>> * Function: Allows user to 
>>>> * Dependencies: C-Dashboard, Calendar

**Order Confirmation** --- _ID_: Confirm
>>>>> * Function: Provides a confirmation of the reservation in the Shopping Cart. 
>>>>> * Dependencies: Cart

**Current Reservations** --- _ID_: Reservations
>> * Function: Displays the user's current orders with name of the vehicle, features, and how long the reservation will last. 
>> * Dependencies: C-Dashboard

**Calendar View** --- _ID_: Calendar
>>> * Function: Shows a calendar page that highlights which dates the user has a reservation for. 
>>> * Dependencies: Reservations

**Update Account Info** --- _ID_: C-Update
>> * Function: Allows the user modify their account details (name, email, password, etc.) 
>> * Dependencies: C-Dashboard

**Client Logout** --- _ID_: C-Logout
>> * Function: Logs the user out of the app. 
>> * Dependencies: C-Dashboard

### **3.1.6 Dealership UI Elements**

**Dealership Dashboard** --- _ID_: D-Dashboard 
> * Function: A landing page after login. Hosts a number of features the user can use to do various tasks. 
> * Dependencies: Login

**View Inventory** --- _ID_: Inventory
>> * Function: A page that displays the entire inventory available to be reserved by the client. The user can add or delete vehicles here. 
>> * Dependencies: D-Dashboard

**Add Vehicle** --- _ID_: Add
>>> * Function: A page that allows the user to add a vehicle and specify features to the local database. 
>>> * Dependencies: Inventory

**Delete Vehicle** --- _ID_: Delete
>>> * Function: A page that allows the user to delete a vehicle from the local database. 
>>> * Dependencies: Inventory

**Update Account Info** --- _ID_: D-Update
>> * Function: Allows the user modify their account details (name, email, password, etc.) 
>> * Dependencies: D-Dashboard

**Client Logout** --- _ID_: D-Logout
>> * Function: Logs the user out of the app. 
>> * Dependencies: D-Dashboard

### **3.1.7 Administrator UI Elements**

**Administrator Dashboard** --- _ID_: A-Dashboard 
> * Function: A landing page after login. Hosts a number of features the user can use to do various tasks. 
> * Dependencies: Login

**View Accounts** --- _ID_: Accounts
>> * Function: Displays a list of user accounts currently registered on the app. 
>> * Dependencies: A-Dashboard

**Delete Account** --- _ID_: UserDelete
>>> * Function: Lets the admin delete a user account from the app. 
>>> * Dependencies: Accounts

**Administrator Logout** --- _ID_: A-Logout
>> * Function: Logs the user out of the app. 
>> * Dependencies: A-Dashboard

### **3.2 Functional Requirements**

## 3.3 Non-Functional Requirements 
**3.3.1 NFR1**
>> * ID: Performance  
>> * DESC: When the Android application starts on the emulator, it shouldn’t take less than 5 seconds to load the home screen for users to access. 

**3.3.2 NFR2**
>> * ID: User Login Authentication  
>> * DESC: If the user logins 3 times, the user will be locked out of the account automatically. 

**3.3.2 NFR 3**
>> * ID: Ability to Adapt to Different Screen Sizes on Android 
>> * DESC: When the Android Application is displayed on Android, it should be able to adapt to any Android’s different screen sizes. 

## 3.4 Security Requirements 

If the user logins 3 times, the user will be locked out of the account automatically for the sake of protecting account from hackers. 

## 4 Prioritization 



## 5 Diagrams

### **5.1 Use Case**



### **5.2 Class Diagram**


### **5.3 Sequence Diagrams**



### **5.4 Wireframes**