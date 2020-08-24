
Software Requirements Specification
for
Blog71
Prepared by
(SK JIHADI HAQUE JISHAN(1420866042))
30-07-2020 


Table of Contents
Table of Contents	                                  ii
Revision History	                                  ii
1.	Introduction	                                   1
1.1	Purpose                                        	1
1.2	Document Conventions	                        1
1.3	Intended Audience and Reading Suggestions	1
1.4	Product Scope                           	1
1.5	References                              	2
2.	Overall Description                      	2
2.1	Product Perspective	                        2
2.2	Product Functions	                        3 
2.3	User Classes and Characteristics              	3
2.4	Operating Environment	                        3
2.5	Design and Implementation Constraints	        3
2.6	User Documentation	                        3
2.7	Assumptions and Dependencies	                3
3.	External Interface Requirements         	4
3.1	User Interfaces	                                4
3.2	Hardware Interfaces	                        4
3.3	Software Interfaces	                        4
3.4	Communications Interfaces                  	4
4.	System Features	                                5
4.1	Functional Requirement 1	                5
4.2	Functional Requirement 2	                9
5.	Other Nonfunctional Requirements	       11
5.1	Performance Requirements	               11
5.2	Security Requirements	                       12
5.3	Software Quality Attributes	               12
5.4	Business Rules	                               13
6.	Other Requirements	                       14
Appendix A: Glossary	                               14
Appendix B: Analysis Models                            15
Appendix C: To Be Determined List	               15
 
Revision History
Name	Date	Reason for Changes	Version
			
			


 
1.	Introduction
This section describes the scope and the overview of everything included in our project BLOG71 in this SRS document. The abbreviations and definitions that are used in this SRS are also described.
1.1	Purpose 
The purpose of this Software Requirements Specification (SRS) is to define and describe the functions and specifications of our project BLOG71. This Software Requirements Specification illustrates, in clear terms, the system’s primary uses and required functionality so that the next developers can easily understand what we did and how to change anything if it is required.
1.2	Document Conventions
Main Section Titles

    Font: Times New Roman
    Face: Bold
    Size: 18

Sub Section Titles

    Font: Times New Roman
    Face: Bold
    Size: 14

Other Text Explanations

    Font: Times New Roman
    Face: Normal
    Size: 12
1.3	Intended Audience and Reading Suggestions
The SRS is intended for software developers, designers, project managers and testers. The document is intended to be read sequentially as it is. 
1.4	Product Scope
Blog71 is an online platform where people can communicate with each other. People can share their thoughts in their post, they will able see the post of other’s people and can give react, comment on that particular post.
Also there will be few linked news portal and necessary website which may help the user’s.  

1.5	References
[1] IEEE Software Engineering Standards Committee, “IEEE Std 830-1998, IEEE Recommended
Practice for Software Requirements Specifications”, October 20, 1998
[2] "Syque," [Online]. Available: http://syque.com/quality_tools/tools/Tools104.htm. 

2.	Overall Description
This section will give an overview of the whole system. The system will be explained in its context to show how the system interacts with other systems and introduce the basic functionality of it. It will also describe what type of stakeholders that will use the system and what functionality is available for each type. At last, the constraints and assumptions for the system will be presented.
2.1	Product Perspective
This system will consist of one web portal. The web portal will be used by registered user’s. The buyers can buy and the sellers can upload their product descriptions.
The web application will have a database to store  user data. The web portal will have read, write and modify access of the database. All database communication will happen through internet.
2.2	Product Functions

The web portal will have two parts, one for the administrator and another one is for the users. The web portal will be accessible from any device as it won’t have any hardware constrain. The admins of the portal will be able to add new user’s with details, remove violent content and also get analytical data from post..
2.3	User Classes and Characteristics
There are two types of users of the platform. The users and the administrators.

The user’s will be able to use the web app. They can use all the features the web app provides.

The administrator can monitor all kinds of activities done by the user’s, The administration can edit, delete, and add the user.  
.
2.4	User Documentation
The platform is just entering development stage. Once the development is completed and a prototype a released user documentation will be provided.
2.5	Assumptions and Dependencies
Proper browser should be used for the web app and a stable internet connection is required.





3.	External Interface Requirements
All inputs and outputs necessary for the requirements will be specified in this section. Hardware, Software and communication interfaces will also be characterized here.
3.1	User Interfaces
When the user uses the service for the first time, they will be prompted the registration page. Already registered users can select to login through a button which will bring them to a log-in page. Name, Password, Address, Phone Number will be collected from the registration page. Users should be able to login by using their email and password.
User can omit the login process on the web version of the system, they will be opted to login in future if they make a purchase.
If the user is already logged into the system, they will land on the home page. The home page will show the most recent uploaded post of other user’s. 
Every user will have a profile page from where they can view/edit their user information. They can also delete their account from this page. 
Also every user can post their comments on other’s post and can also able to give react. User can also view each other profile.

3.2	Hardware Interfaces
The web version has not any special hardware requirements. So, the system will not have any hardware interface. 

3.3	Software Interfaces
The website will communicate with the database via internet. There will be a interfaces for our website. The platforms will consist of operations regarding read and write of data.
3.4	Communications Interfaces
The means of communication between the different part of the system is not important and will be handled by the operations provided by the browser or operating system.


4.	System Features
This section includes the requirements that describe all the essential functions of the system.
The naming convention will follow the following conventions
PFRx – Primary functional requirement
SFRx – Secondary functional requirement

4.1 Functional Requirement 1

4.1.1 Functional requirement 1.1

TITLE: User Registration
ACTOR: User
PURPOSE: Register the user information
OVERVIEW: For accessing  the website then the user should be able to register into the system. The user must provide Name, Password, Address, Phone Number, address.
TYPE: Primary function
PRIORITY: High
COURSE OF EVENTS: 
	I) Open the  website
	II) Enter all the information
	III) Click on register
ALTERNATIVE COURSE OF EVENTS:
	I) Email not match with regex, show error: “Please provide a valid email”
	II) Password is less than 6 digits, show error: “Password must include at least 6 digits”
	III) Any field left blank, show error: “All the fields must be filled up”

4.1.2 Functional requirement 1.2

TITLE: User Login
ACTOR: User
PURPOSE: Login the user
OVERVIEW: Given that the user is already registered, the user will be able to login by providing the email and password.
TYPE: Primary function
PRIORITY: High
DEP: PFR1
COURSE OF EVENTS: 
	I) Select “Already Registered” button from the registration page.
	II) Enter email and password
	III) Click on login
ALTERNATIVE COURSE OF EVENTS:
	I) Email not exist, show error: “This email is not registered yet. Please Register first.”
	II) Password does not match: “Password or email is not correct. Please retry!”	
	III) Any field left blank, show error: “All the fields must be filled up”








4.1.3 Functional requirement 1.3

TITLE: Search
ACTOR: User 
PURPOSE: Search for other people’s post
OVERVIEW: From the home page the user must be able to search for the profile or id they are looking for. The search will find the match the profile. The user will also be able to add tags to shorten their search range.
TYPE: Primary function
PRIORITY: Medium
DEP: PFR2
COURSE OF EVENTS: 
	I) Type the search keywords
	II) Provide Tags (Optional)
	III) Click on search
ALTERNATIVE COURSE OF EVENTS:
I) Search keywords are empty, show error: “Please enter a keyword”

4.1.4 Functional requirement 1.4

TITLE: Post 
ACTOR: User 
PURPOSE: Share their thoughts.
OVERVIEW: After login the user can post share his/her thoughts on his/her timeline, others people can share their thoughts on the comment section and also can give react.
TYPE: Primary function
PRIORITY: High
DEP: PFR2
COURSE OF EVENTS: 
	I) Click on Post your thoughts
ALTERNATIVE COURSE OF EVENTS:
	I) Error! Blank post 

4.1.5 Functional requirement 1.5

TITLE: Visit Profile
ACTOR: User -
PURPOSE: User can view other user’s profile.
OVERVIEW: Important Information like Blood group will be share on user’s profile, So if some one looking for emergency blood he/she can find this among from registered user’s from our blog. 
TYPE: Primary function
PRIORITY: Low
DEP: PFR2
COURSE OF EVENTS: 
	I) Search for profile
	II) Visit profile for viewing the blood group
	III) post a comment if she/he needs that person
ALTERNATIVE COURSE OF EVENTS:
I)	No Key inputted. “please insert keywords”





4.1.7 Functional requirement 1.7

TITLE: Profile Page
ACTOR: User
PURPOSE: View the profile page
OVERVIEW:  Show the user information to the user. This information will include, name, email, phone number, address and Blood group. User will be able to modify any of this information except for the mail. 
TYPE: Primary function
PRIORITY: Low
DEP: PFR2
COURSE OF EVENTS: 
	I)  Select Profile button from home
	II) Select any field
	III) Modify the selected field
	IV) Click on update information
ALTERNATIVE COURSE OF EVENTS:
	I) Data not downloaded properly, show error: “Couldn’t connect to server, please check your internet connection and try again later!”
			
4.1.8 Functional requirement 1.8	

TITLE: Home Page
ACTOR: User
PURPOSE: View the Home page
OVERVIEW:  Home page can be accessed from various other views. It is assumed that this page is accessed by clicking on Home button. The other’s peoples shared post’s will then be shown here. User can can give comment and react to other’s post from this view.
TYPE: Primary function
PRIORITY: High
DEP: none
COURSE OF EVENTS: 
	I)  Select the post
	II) Type comment and click post.
ALTERNATIVE COURSE OF EVENTS:
	I) Homepage details not downloaded in time limit of 30 seconds, show error: “Couldn’t connect to server, please check your internet connection and try again later!”
		-Appear retry button

4.1.9 Functional requirement 1.9	

TITLE: Administrator Login
ACTOR: Admin
PURPOSE: Login the admin
OVERVIEW:  Given that the admin is already registered the admin will be able to login in trough a web portal.
TYPE: Primary function
PRIORITY: High
DEP: none
COURSE OF EVENTS: 
	II) Enter email/username and password
	III) Click on login
ALTERNATIVE COURSE OF EVENTS:
	I) Email not exist, show error: “This email/user is not registered yet. Please Register first.”
	II) Password does not match: “Password or email is not correct. Please retry!”	
	III) Any field left blank, show error: “All the fields must be filled up”

4.1.10 Functional requirement 1.10	

TITLE: Admin Dashboard
ACTOR: Admin
PURPOSE: View the admin dashboard
OVERVIEW:  The admin dashboard will show overview and analytics, recent activity and latest activities by user’s.
TYPE: Primary function
PRIORITY: High
COURSE OF EVENTS: 
	I)  Delete inappropriate status
	II) View user’s post
ALTERNATIVE COURSE OF EVENTS:
	I) No activities to view


4.1.8 Functional requirement 1.12

TITLE:  Menu
ACTOR: Admin
PURPOSE: Add new, remove or edit existing user’s
OVERVIEW:  The admin will be able to approve pending registered user’s. S/He will also be able to remove or edit existing user id. 
TYPE: Primary function
PRIORITY: High
COURSE OF EVENTS: 
	I)  Adding a new ID
	II) Edit existing ID
	III)Remove existing ID
	
ALTERNATIVE COURSE OF EVENTS:
	I) No ID to edit/delete
	 

4.9 Functional Requirement 2

4.2.2 Functional requirement 2.2

TITLE: Check Password
ACTOR: System
RAT: Match the password
DESC:  Match password entered by the user during login. The inserted password will be matched against the one stored in the database.
TYPE: Secondary function
PRIORITY: High
COURSE OF EVENTS: 
	I)  Get password from user
	II) Get password from databases
	III) Match if both the passwords are the same.

ALTERNATIVE COURSE OF EVENTS:
	I) The errors will be handled by the view using this function



5.	Other Nonfunctional Requirements
5.1	Performance Requirements
The requirements in this section provide a detailed specification of the user interaction with the software and measurements placed on the system performance.


5.1.1 Prominent search feature

TITLE: Prominent search feature
OVERVIEW: The search feature should be prominent and easy to find for the user.
PURPOSE: In order to for a user to find the search feature easily.


5.1.2 Usage of the search feature

TITLE: Usage of the search feature
OVERVIEW: The different search options should be evident, simple and easy to understand.
PURPOSE: In order to for a user to perform a search easily.
DEP: none

5.1.3 Usage of the result in the list view

TITLE: Usage of the result in the list view
OVERVIEW: The results displayed in the list view should be user friendly and easy to understand. Selecting an element in the result list should only take one click.
PURPOSE: In order to for a user to use the list view easily.


5.1.4 System dependability

TAG: SystemDependability
GIST: The fault tolerance of the system.
SCALE: If the system loses the connection to the Internet or missing any sensor, the user should be informed.
METER: Measurements obtained from 1000 hours of usage during testing.
MUST: 100% of the time.


5.2	Security Requirements
5.2.1 Communication Security

TAG: CommunicationSecurity
GIST: Security of the communication between the system and server.
SCALE: The messages should be encrypted for log-in communications, so others cannot get user-name and password from those messages.
METER: Attempts to get user-name and password through obtained messages on 1000 log-in session during testing.
MUST: 100% of the Communication Messages in the communication of a log-in session should be encrypted.
Communication Messages: Defined: Every exchanged of information between client and server.

5.2.1 Admin Login Security

TAG: Admin Login Account Security
GIST: Security of accounts.
SCALE: If an admin tries to log in to the web portal with a non-existing account then the admin should not be logged in. The admin should be notified about log-in failure.
METER: 1000 attempts to log-in with a non-existing user account during testing.
MUST: 100% of the time.

5.2.2 Admin Account Security

TAG: Admin Account Security
GIST: Security of admin accounts.
SCALE: An admin and IP address should not be able to log-in to the web portal for a certain time period after three times of failed log-in attempts.
METER: 1000 attempts to log-in during the lock period after user account has been locked because of failed log-in attempts of three times.
MUST: The locking period should be half an hour, and during that period the log-in function is disabled.

5.2.3 User Account Security

TAG: User Create Account Security
GIST: The security of creating account for users of the system.
SCALE: If a user wants to create an account and the desired user name is occupied, the user should be asked to choose a different user name.
METER: Measurements obtained on 1000 hours of usage during testing.
MUST: 100% of the time.







5.3	Software Quality Attributes
The requirements in this section specify the required reliability, availability, and maintainability of the software system.



5.3.1 Reliability

TAG: System Reliability
GIST: The reliability of the system.
SCALE: The reliability that the system gives the right result on a search.
METER: Measurements obtained from 1000 searches during testing.
MUST: More than 98% of the searches.
PLAN: More than 99% of the searches.
WISH: 100% of the searches.

5.3.2 Availability

TAG: System Availability
GIST: The availability of the system when it is used.
SCALE: The average system availability (not considering network failing).
METER: Measurements obtained from 1000 hours of usage during testing.
MUST: More than 98% of the time.
PLAN: More than 99% of the time.
WISH: 100% of the time.

5.4	Business Rules
Post of illegal and inappropriate things are not allowed. Administrator can view all user information obtained from user registration
Backup and Recovery: Keep proper system wide backups and the backup cycle should be regular and frequent enough.

