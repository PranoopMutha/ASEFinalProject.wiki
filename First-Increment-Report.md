**I.	Introduction**
<p>It is a system for knowledge and expertise exchange between people. No money is involved, one person provides a service to another person to get some points in the app, and those points can only be used to get services from other people. After each service, a rating is available to measure the performance and attitude of the service provider, which is one of the factors used in calculating points rate. As future developers, we wanted to develop this application which will be useful to many of the developers like us, who wanted to showcase their skills to promote themselves and be successful in their future endeavors. So, we are restricting the field of work to IT Industry.</p>


II.	**Project Goal and Objectives**

**<p>•	Overall Goal:** 
To create a global crowd sourcing marketplace website which allows the potential employers to post jobs that someone can bid to compete for it and complete it more effectively and economically.</p>
**<p>•	Specific Objectives:**
<p>Many people with valuable experience and multiple talents are either not working, or doing something that is not related to their knowledge and talent; so, it is necessary to have a system that utilizes every talent and/or knowledge that a person might have. </p>

**•	Specific Features:**
1. Google API: This API is used for the OAuth Google login.
1. Facebook API: This API is also used for the OAuth FB login.
1. Google Maps API: We are integrating our application with Maps to search a hiring employee nearby, if needed to meet personally to discuss the ideas.
1. Bitcoin Developer API: This API uses the block chain wallet method which is an easy method for websites to receive the bitcoin payments.

**•	Significance:**
* Helps to develop individual profiles as they complete more work.
* Get to know more people working in different areas of interest.
* The employers and employees can find each other.
* Post work for site members bidding on in a competitive tender process.
* Awarding points for the work done and in turn the points can be encashed.
* We can also receive reviews and suggestions from the other peers and vice-versa.
* Initial registration fee and some free points awarded as a joining bonus.

**III.	Project Plan (using Zen Hub Tool)**
1)	Schedule for four different increments 
•	Stories (Issues): Scenario and Use case specification
•	Service Design (detailed service design, unit test design)
•	Service Implementation (Implementation and Testing)
2)	Project Timelines, Members, Task Responsibility
•	Project Timelines:

**Increment 1 and 2:**
* Task 1: Design a login page and sign in using Google Login.
* Task 2: Design a login page and sign in using Facebook Login.
* Task 3: Design a register page and sign up for the application.
* Task 4: Create Profile Pages for the employee to enter his background information and integrating the profile pages.
* Task 5: (Common Task): Research on Push Notification and setting up the environment for the application.

**Increment 3:**
* Task 1: Retrieving jobs related to the user profile. 
* Task 2: Integrating Google Maps API for searching users nearby.
* Task 3: Developing Users Profile.
* Task 4: Connecting with the External DB
* Task 5: (Common Task): Research on Bitcoin API.

**Increment4:**
* Task 1: Integrating Bitcoin API
* Task 2: Integrating whole application and redirecting pages.

**3)	Burndown Chart**
These are the images for the milestones for the four increments.
<img src="https://github.com/PranoopMutha/ASEFinalProject/blob/master/Documentation/Burndown%20chart%201.PNG">

<img src="https://github.com/PranoopMutha/ASEFinalProject/blob/master/Documentation/Burndown%20chart%202.PNG">

<img src="https://github.com/PranoopMutha/ASEFinalProject/blob/master/Documentation/Burndown%20chart%203.PNG">

<img src="https://github.com/PranoopMutha/ASEFinalProject/blob/master/Documentation/Burndown%20chart%204.PNG">

<img src="https://github.com/PranoopMutha/ASEFinalProject/blob/master/Documentation/Burndown%20chart%205.PNG">

     
IV.	First Increment Report
**•	Existing Services/ REST API**
<p>As of now, we are not using any REST API, we are still in the research process of connecting to external DB and we will be mostly using SQL DB to fetch the data from the external resource.</p>

**<p>•	Detail Design of Features**</p>
<p>The key features of the project are divided into tasks for each of the team member for each increment.</p>

<p>Starting with the first couple of increments, we will be working on Login, Register and User Profile Pages and redirecting the login page to the home page using OAuth Logins. The User profile pages will be including all the background information of the user such as the educational background, personal details, work experience etc. In the above tasks, the login page with Google will be taken care of Vinay Jaibheem, the login with Facebook will be taken care of Lakshmi, Registration Page will be taken care of Dinesh and the profile pages will be taken care of Pranoop. The profile page also includes the integration of DB with it. In addition, the whole team will be researching on both how to integrate with DB and on the PUSH Notification and setting up the environment for application.</p>

<p>Moving to the third increment, retrieving jobs related to the user profile will be done by Pranoop. Once the user updates his skills in the profile, the jobs matching to it will be displayed. In detail, the skills will be taken as a filter for retrieving jobs that are best suited for the user. Next, Integrating Google Maps API will be taken care of Vinay Jaibheem, which helps the employer to meet the employee sometimes if in case there is a need to meet in person or he wants someone to work within their office premises. Developing users profile will be taken care of Lakshmi, which will be including features like notifications or projects list done by the user etc. and finally, connecting with external DB will be taken care of Dinesh. The whole team will be working on the research of the Bitcoin API. This is the API which is used for payment transfer in our application, which is a type of crypto currency.</p>

<p>Finally moving to the fourth increment, Pranoop and Vinay will be working on the Bitcoin API for payments mainly and the whole team will be working on the integrating and documentation, and the presentation part of the application.

**•	Testing**
**At each phase of the application, the testing goes on and the whole team will be part of this throughout the process of the application.

**•	Implementation**
As of now, we are trying to implement the project in both web as well as mobile app, but according to the time and constraints of the team members, we may limit to web application only. We will be using HTML5, CSS3, Angular JS, JSON, SQL DB as the primary technologies and other couple of technologies or tools, if needed.

**•	Deployment**
The whole project will be deployed to the GitHub for each increment for sure and whenever we are completed with the tasks within the increment. PFB the GitHub link and WIKI for our final project:

GitHub Link: https://github.com/PranoopMutha/ASEFinalProject
Wiki Link: https://github.com/PranoopMutha/ASEFinalProject/wiki

**•	Project Management**
o	Implementation Status Report
o	Work Completed
* Description: Creating Use Case Diagram, Sequence Diagram, Wire Frames, Register and the Login Pages in WebStorm, Issues and First Increment Report
* Issues, Sequence Diagram and Register Page – Pranoop
* Google Login and Class Diagram – Vinay Jaibheem. 
* Facebook Login and Wire Frames – Lakshmi
* Architecture Diagram and Login Page - Dinesh
* Documentation – Vinay, Pranoop, Lakshmi and Dinesh

1. Work to be Completed 
OAuth Login
Research on SQL DB 

•	Bibliography
www.freelancer.com
www.developers.google.com
www.developers.facebook.com
www.blockchain.info/api
