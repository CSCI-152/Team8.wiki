# PDMS (Patient Doctor Management System)

## 1. Introduction

### **1.1 Purpose**
PDMS is a mobile application that will help patients schedule their appointments with doctors online. This platform is for patients who are unable to see their doctor in person to schedule their appointments. 

### **1.2 Scope**


Three different user types can access the software:

* Patient
* Doctor
* App Admin

### **1.3 Overview**

This document will go over PDMS and its functions. In the second section, the document will go over the functionality of the application. It will tell of the design that the application will take and how it works. The third section will further explains the functions of the application and list the non-functional requirements. 

## 2 Description

### **2.1 Application Components**

![](https://github.com/CSCI-152/Team8/blob/main/PDMSProjectComponents.png)

### **2.1.1 Patient, Doctor, and Admin**

The patient, doctor, and admin are the users that interact with the server. Interacting with the server will be how the user get most of the information and data. 

### **2.1.2 Patient**
The patient interfaces with the server, which in turn hosts the database holding the data that the patient interacts with. Personal details such as name, email, address, and password are stored using encrypted techniques. The patient also searches for dates using a remote database, and features are able to be filtered and isolated to finalize a choice for their respective appointments with their doctors.


### **2.1.3 Doctor**
The Doctor has the same login as Patient. The only difference is that doctor will be able to login with the checkbox availability in the register. Most of the personal details of the appointment can be stored using encrypted methods. Patients' history from their patient charts to be looked into by the doctor  are stored in a remote database.


### **2.1.4 App Admin**
The administrator also has the same login as doctor and patient. The admin is able to login with the checkbox availability, which makes it separate from the patient or the doctor types. It is strictly for maintaining the list of users (patients) with the capability of account deletion.

### **2.1.5 Server**

The server is driven by Google, and all authentication read/write traffic utilizes it through the means of their Firebase platform.

### **2.1.6 Remote Database**

This project uses Google's Firebase database, which is a platform designed for mobile applications such as PDMS using an Android OS and is classified as a BaaS (Backend-as-a-Service).


## 3 Requirements

### 3.1 External Interface Requirements

### **3.1.1 Patient UI Requirements Overview**

* Login
* Registration
* Dashboard
* Settings
* Search
* Profile
* Bill
* Reservation
* Calendar
* Reservation List
* Dosage 
* Contact Us
* About Us

### **3.1.2 Doctor UI Requirements Overview**

* Login
* Registration
* Dashboard
* Patient Chart
* Prescription
* Hospital Registration 
* Appointment Page 

### **3.1.3 Administrator UI Requirements Overview**

* Login
* Registration
* Account Search
* Modify Bill 

### **3.1.4 Shared UI Elements**

**Login Screen** --- _ID_: Login
> * Function: Allows the patient to login to the app. 
> * Dependencies: None

**Registration Screen** --- _ID_: Register
>> * Function: Allows the patient to register an account to use the app. 
>> * Dependencies: Login

### **3.1.5 Patient UI Elements**

**Patient Dashboard** --- _ID_: C-Dashboard
> * Function: A landing page after login. Hosts a number of features the client can use to do various tasks. 
> * Dependencies: Login

**Search Hospitals** --- _ID_: Search
>> * Function: Searches for doctor based on a number of filters customized by the user. 
>> * Dependencies: P-Dashboard

**Calendar and Reservation** --- _ID_: Reservation
>>> * Function: Allows the user to reserve appointment based on their search criteria on the Search page. 
>>> * Dependencies: P-Search, P-Calendar and Reservations

**Calendar and Reservation** --- _ID_: Calendar
>>>> * Function: Allows user to 
>>>> * Dependencies: P-Dashboard, P-Calendar and Reservations

**Order Confirmation** --- _ID_: Settings 
>>>>> * Function: Provides a confirmation of discounts and doctor additions in the Search. 
>>>>> * Dependencies: C-Settings

**Current Prescription** --- _ID_: Patient Dosage
>> * Function: Displays prescription for patient to refer to from doctor dashboard. 
>> * Dependencies: D-Dashboard, D-Prescriptions

**Calendar View** --- _ID_: Calendar
>>> * Function: Shows a calendar page that highlights which dates the user has a reservation for. 
>>> * Dependencies: P-Calendar and Reservations

**Reservation List** --- _ID_: C-Reservation List
>> * Function: Allows the patient to view appointments
>> * Dependencies: P-Calendar and Reservation 

**Contact Us Information** --- _ID_: C-Contact Us
>> * Function: Allows the patient to view contact information regarding doctors and admins
>> * Dependencies: P-Contact Us Information

**About Us Information** --- _ID_: C-About Us
>> * Function: Allows the patient to view information about the app. 
>> * Dependencies: P-About Us Information   

**Bill** --- _ID_: Bill
>>> * Function: Shows a calendar page that highlights which dates the user has a reservation for. 
>>> * Dependencies: P-Dashboard, A-Dashboard, A-Admin Modify Bill, D-Patient Chart, D-Dashboard

**Client Logout** --- _ID_: C-Logout
>> * Function: Logs the user out of the app. 
>> * Dependencies: P-Dashboard

### **3.1.6 Doctor UI Elements**

**Doctor Dashboard** --- _ID_: D-Dashboard 
> * Function: A landing page after login. Hosts a number of features the user can use to do various tasks. 
> * Dependencies: Login

**View/Accept/Decline Patient Chart** --- _ID_: Patient Chart 
>> * Function: A page that displays the entire patient history available to be reserved by the doctor. The doctor can add or delete patients and their history here. 
>> * Dependencies: D-Dashboard

**Add Prescription** --- _ID_: Add Prescriptions
>>> * Function: A page that allows the user to add medications and specify features to the database. 
>>> * Dependencies: D-Prescription

**Display Prescription** --- _ID_: Display Prescriptions 
>>> * Function: A page that allows the user to display medications from the remote database (Firebase). 
>>> * Dependencies: D-Prescription

**Doctor Appointments** --- _ID_: D-Doctor Appointments
>> * Function: Allows doctors to view appointments from list.  
>> * Dependencies: D-Dashboard, P-Calendar and Reservation, D-Patient Chart, 

**Hospital Registration** --- _ID_: D-Register Hospital
>> * Function: Allows doctor to register hospital to be put on reservation or search   
>> * Dependencies: D-Dashboard, P-Search, P-Calendar and Reservation

**Client Logout** --- _ID_: D-Logout
>> * Function: Logs the user out of the app. 
>> * Dependencies: D-Dashboard

### **3.1.7 Administrator UI Elements**

**Administrator Dashboard** --- _ID_: A-Dashboard 
> * Function: A landing page after login. Hosts a number of features the user can use to do various tasks. 
> * Dependencies: Login

**Add, View, and Delete Accounts** --- _ID_: Admin Account Search
>> * Function: Displays a list of patient accounts currently registered on the app. 
>> * Dependencies: A-Dashboard, A-Admin Account Search

**Modify Fees** --- _ID_: Admin Modify Fees
>>> * Function: Lets the admin modify fees for the appointment.  
>>> * Dependencies: A-Modify Fees, P-Bill 

**Administrator Logout** --- _ID_: A-Logout
>> * Function: Logs the patient out of the app. 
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
![](https://github.com/CSCI-152/Team8/blob/main/ProjectGnatt.png)


## 5 Diagrams

### **5.1 Use Case**
![](https://github.com/CSCI-152/Team8/blob/main/CSCI%20152%20Use%20Case%20Diagram.png)
![](https://github.com/CSCI-152/Team8/blob/main/CSCI%20152%20Use%20Case%20Diagram%20%232.png)
![](https://github.com/CSCI-152/Team8/blob/main/CSCI%20152%20Use%20Case%20Diagram%20%233.png)


### **5.2 Sequence Diagrams**
![](https://github.com/CSCI-152/Team8/blob/main/CSCI%20152%20Sequence%20Diagram.png)
![](https://github.com/CSCI-152/Team8/blob/main/CSCI%20152%20Sequence%20Diagram%20%232.png)
![](https://github.com/CSCI-152/Team8/blob/main/CSCI%20152%20Sequence%20Diagram%20%233.png)


### **5.3 Wireframes**
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Login%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Register%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Forgot%20Password%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Dashboard%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Admin%20Dashboard.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Doctor%20Dashboard.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Profile%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Search%20Wireframe%20%231.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Search%20Wireframe%20%232.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Calendar%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Reservation%20Wireframe%20%231.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Reservation%20Wireframe%20%232.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Settings%20Page.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Contact%20Us%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Contact%20Us%20Wireframe%20%231.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Contact%20Us%20Wireframe%20%232.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Contact%20Us%20Wireframe%20%233.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Contact%20Us%20Wireframe%20%234.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20About%20Us%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Dosage%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Bill%20Wireframe%20%231.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Bill%20Wireframe%20%233.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Bill%20Wireframe%20%233.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Reservation%20List%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Reservation%20List%20Wireframe%20%232.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Doctor%20Appointments%20Wireframe%20.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Doctor%20Patient%20Chart%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Doctor%20Medications%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Doctor%20Medications%20Wireframe%20%232.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Doctor%20Register%20Hospital%20Wireframe%20.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Admin%20Account%20Search.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Admin%20Fees%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Admin%20Fees%20Update%20Dialog%20Wireframe%20.png)