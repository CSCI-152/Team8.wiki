# PDMS (Patient Doctor Management System)

## 1. Introduction

### **1.1 Purpose**
PDMS is a mobile application that will help patients not only schedule their appointments with doctors online, but get recommended dosage to get better. This platform is for patients who are unable to see their doctor in person to schedule their appointments. 

### **1.2 Scope**


Three different user types can access the software:

* App Patient
* App Doctor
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

**Patient Logout** --- _ID_: P-Logout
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

**Doctor Logout** --- _ID_: D-Logout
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

**Admin Logout** --- _ID_: A-Logout
>> * Function: Logs the patient out of the app. 
>> * Dependencies: A-Dashboard

### **3.2 Functional Requirements**

**3.2.0 FR0**
>> * ID: FR0 – Login
>> * DESC: The login page for any type of user to login into their account.
>> * Rat: For any type of user to login into the app whether it be patient, doctor, or admin.
>> * DEP: None

**3.2.1 FR1**
>> * ID: FR1 – User Registration 
>> * DESC: Any type of user can access the register through the login page. The user provides name, email and password to be register.
>> * RAT: For the user (patient, doctor, and admin) to register on the application
>> * DEP: FR0

**3.2.2 FR2**
>> * ID:FR2 –  Patient Dashboard
>> * DESC: After patient login, they will go to the dashboard. The dashboard will have option such as search, reservation, settings, profile, and more for the user the navigate.
>> * RAT: For the user to navigate to other functions of their respective dashboard
>> * DEP: FR1

**3.2.3 FR3**
>> * ID: FR3 – Profile
>> * DESC: In the Dashboard, patient can go to profile. Profile allows user to view the info they set. 
>> * RAT: For user to view self-info
>> * DEP: FR3

**3.2.4 FR4**
>> * ID: FR4 – Edit Profile
>> * DESC: Patient can change and update their profile. Can be access through profile.
>> * RAT: For user to change and update profile
>> * DEP: FR4

**3.2.5 FR5**
>> * ID: FR5 – Search
>> * DESC: Search can be access through dashboard. Search allow the patient to search for their doctors if they need help on finding the right one to have an appointment with. 
>> * RAT: For patient to search doctor
>> * DEP: FR2

**3.2.6 FR6**
>> * ID: FR6 – Appointment Reservation
>> * DESC: After choosing appointment, patient will go to the reservation to schedule appointment. 
>> * RAT: For user the reserve appointment
>> * DEP: FR6

**3.2.7 FR7**
>> * ID: FR7 – Calendar
>> * DESC: Calendar can be access through dashboard and reservation. Calendar allow user to view their reservations.
>> * RAT: For patient to view reservations.
>> * DEP: FR2, FR6

**3.2.8 FR8**
>> * ID: FR8 – Settings 
>> * DESC: Patient can turn on notifications for discounts or new addition of doctors.
>> * RAT: For confirming new discounts or new doctors.
>> * DEP: FR2, FR8

**3.2.9 FR9**
>> * ID: FR10 – Patient Bill 
>> * DESC: Patient can view their respective bill 
>> * RAT: For patient to view their respective bill 
>> * DEP: FR20

**3.2.10 FR10**
>> * ID: FR10 – Patient Dosage 
>> * DESC: Patient can view their respective doctor's prescription. 
>> * RAT: For patient to view their respective doctor's prescription
>> * DEP: FR13, FR10

**3.2.11 FR11**
>> * ID: FR11 – Patient Contact Us
>> * DESC: Patient can view their contact information about doctors and admin.  
>> * RAT: For patient to view their contact information. 
>> * DEP: FR2

**3.2.12 FR12**
>> * ID: FR12 – Patient About Us 
>> * DESC: Patient can learn about the purpose of the app. 
>> * RAT: For patient to learn more about the app. 
>> * DEP: FR2

**3.2.13 FR13**
>> * ID: FR13 – Patient Reservation List
>> * DESC: Patient can view reservation list.  
>> * RAT: For patient to view their appointment information. 
>> * DEP: FR5, FR6, FR7 

**3.2.14 FR14**
>> * ID: FR14 – Doctor Dashboard
>> * DESC: Through dashboard, doctor can view features.  
>> * RAT: For doctor to view features. 
>> * DEP: FR0, FR1

**3.2.15 FR15**
>> * ID: FR15 – Doctor Appointments
>> * DESC: Through dashboard, doctor can view appointments. 
>> * RAT: For doctor to view appointments. 
>> * DEP: FR10, FR7, FR6

**3.2.16 FR16**
>> * ID: FR16 – Doctor Prescription
>> * DESC: Doctor can add prescription and doctor can view prescriptions he's written. 
>> * RAT: For doctor to view and update prescription.
>> * DEP: FR10

**3.2.17 FR17**
>> * ID: FR17 – Doctor Patient Chart
>> * DESC: Patient Chart allows doctor to view appointments. Doctor can accept or decline. 
>> * RAT: For doctor to view appointments.
>> * DEP: FR12, FR6, FR7

**3.2.18 FR18**
>> * ID: FR18 – Doctor Hospital Reservation 
>> * DESC: Doctor can add hospital to search.
>> * RAT: For doctor to add hospital. 
>> * DEP: FR5, FR6, FR7, FR14, FR16

**3.2.19 FR19**
>> * ID: FR19 – Admin Dashboard
>> * DESC: Through dashboard, admin can view features.  
>> * RAT: For admin to view features. 
>> * DEP: FR0, FR1

**3.2.20 FR20**
>> * ID: FR20 – Admin Account Search
>> * DESC: Allow admin to view, update, add, or delete patient accounts
>> * RAT: Allow admin to view patient accounts. 
>> * DEP: FR20

**3.2.21 FR21**
>> * ID: FR21 – Admin Modify Fees 
>> * DESC: Allow admin to modify fees 
>> * RAT: Allow admin to modify fees.  
>> * DEP: FR19, FR9

**3.2.22 FR22**
>> * ID: FR21 – Logout 
>> * DESC: Allow any type of user to logout
>> * RAT: Allow admin to logout  
>> * DEP: FR22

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
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Doctor%20Dashboard%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Profile%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Search%20Wireframe%20%231.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Search%20Wireframe%20%232.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Calendar%20Wireframe.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Reservation%20Wireframe%20%231.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Reservation%20Wireframe%20%232.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Patient%20Settings%20Wireframe.png)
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
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Admin%20Modify%20Fees%20Wireframe%20%231.png)
![](https://github.com/CSCI-152/Team8/blob/main/PDMS%20Admin%20Modify%20Fees%20Wireframe%20%232.png)

## 6 HIPS
PDMS not only helps improve communication between patients and doctors due to the impact COVID-19 has on patients and doctors in terms of making it easier for patients to schedule their appointments online with their respective doctors and for doctors to prescribe recommended dosages to their respective patients. For instance, patients normally have to wait in line to schedule their appointments with their doctors and receive recommended dosages after their appointments in the hospitals, which is time-consuming.
 
This problem can be solved by offering a management system that patients and doctors can use. PDMS allows any type of user (patient, doctor, admin) to make their own accounts and go to their respective dashboards. Patients can have the option to schedule their appointments with their respective doctors through searching their doctors and scheduling their appointments one week in advance. After reserving their appointment, Doctors have the option to accept/decline the patient’s appointment and prescribe the recommended dosage to their respective patients. Recommended dosage will be transferred to the patient’s accounts. Patients can also view the bill only if the doctor accepts their appointment and turn on notifications for discounts or prescription reminders. For notifications, the message for discount notification happens once every day and the message for prescription notification happens once every week. Admin has the option to modify the bill and the patients’ accounts. All in all, registering and logging to our app can improve communication between patients and doctors online. 

