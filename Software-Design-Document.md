**Software Design Document**

 **List of Figures**

 Figure 1 Structure of Waterfall

 Figure 2 Class Diagram

 Figure 3 Project Component of Diet Plan Builder

1.	**INTRODUCTION**

1.	Purpose

 The purpose of this Software Design Documentis describing the application which is called Diet Plan Builder and Calorie Counter.

 The target audience is people that want to eat healthy or want to know nutritional values of foods that they eat.

 Diet Plan Builder and Calorie Counter aims to design “Making Diet Program with Calories of foods”asastandaloneapplication. To reach more people we chose android operating systems instead of IPhone operating system \[1\]. This operating system allows the participants to interact with application more easily. These interactions occurs by choosing making a diet planner in application or see nutritional values of foods using their fingers Apartfromplanning diet and seeing nutritional values of foods, this application also includes an expert page so doctors check the diet and make sure it is healthy. This project creates opportunities such as frequent repeating, easier access, efficient cost,etc.

 Android is used to extend approachability of this project. Android is operating system that used in smart phones so it includes managing touchscreen.

 In order to provide a better comprehension, this SDD includes various diagrams such as UML diagram of the project, activity diagram and block diagram.

1.	Scope ofProject

 This document contains a complete description of the design of Diet Plan Builder and Calorie Counter.

 Eclipse Software Development Kit (SDK) is open-source software that means is free under the terms of the Eclipse Public License. The Eclipse Software Development Kit (SDK) includes java development tools. Users can install plug-ins written for Eclipse Platform or write and contribute their own plug-in modules.

 Scripting part of the project is occurred using Java scripts. Java is a general-purpose computer-programming language that is concurrent, class-based and object oriented. \[3\] The reason to choose this language is all members of our group have knowledge of Java or want to have knowledge about it and Java is one of the most important programming language that can be used in Android Studio.

 There are three actors in the application which are participant, expert and admin. Participant can choose Make a Diet or Nutritional Values tabs in application. Make a Diet section is going to using for making a diet with specifications. Nutritional Values section is for see nutritional values of foods. Another actor is expert. It can change diets. Last actor is admin. Admin have permission that can add or remove experts.

1.	Glossary

   **Term**        **Definition**
  ---------------- -----------------------------------------------------------------------------------------------------------------------------------------
   Participant     The user who interacts with the application. Generally persons that want to know nutritional values of foods and want to eat healthy.
   Admin           Person that decide about experts.
   Expert          Persons that check diet plans. Generally dieticians.
   Stakeholders    Any person who has contribution in the project.
   Android         Operating system that generally used for mobile phones.\[1\]

1.	Overview of the Document

The remaining chapters and their contents are listed below.

Section 2 is the Architectural Design which describes the project development phase. Also it contains class diagram of the system and architecture design of the simulation which describes actors, exceptions, basic sequences, priorities, pre-conditions and post conditions. Additionally, this section includes activity diagram of scenario generator.

Section 3 is Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained.

1.5 Motivation

 We are a group of senior students in computer engineering department. As a group, we are interested in android applications. We aimed to combine the fields of education and android technologies in this project. We have chosen Android Studio and for scripting we choose Java because they fit perfectly. We choose android environment which is most popular operating system for smartphones.

1. **ARCHITECTURE DESIGN**

2.1. Program Design Approach

**There are 12 development models;**

Waterfall Model Extreme Programming Methodology

Prototype Methodology Feature Driven Development

Agile Software Development Methodology Joint Application Development Methodology

Rapid Application Development Lean Development Methodology

Dynamic System Development Model Methodology Rational Unified Process Methodology

Spiral Model Scrum Development Methodology

Waterfall Model is very simple and easy to handle according to other development models, that’s why we planning to use Waterfall Model. Waterfall model based on doing the processes into a linear flow with a specified sequence. Also have very important advantages;

**1**. Easy to understand and functional

**2**. Simple enough to handle

**3**. Saves substantially amount of time

**4**. Permits easy testing and analysis

![waterfall-model.jpg]

**Figure 1 Structure of Waterfall Model**

2.1.1 Class Diagram

![Project Diagram.jpg]

**Figure 2 Class Diagram**

When program starts “Start Screen” will display. In start screen user can change language by go to “Choose Language” screen, can sign up by go to “Sign Up” screen, can display the company info by go to “Company Info” screen and can log in as user or expert by go to “User Login Screen(If a diet plan was created before, program goes to User UI (if diet plan is already created) screen)” and “Expert Login Screen”, also user or expert can change password if forgot it by go to “Forgot Password”. In Forgot Password screen user can change password by go to “Change Password” screen by entering e-mail. In User UI screen user can create a diet plan by go to “Diet Plan Builder” or edit diet plan(If a diet plan was created before). After the diet plan created or edited program shows diet plan and its nutritional values by go to “Your Diet Plan” screen. In Expert UI screen expert can control diet plans created by users then can confirm or reject them.

2.2 Architecture Design of Application

2.2.1 Login System

Summary: This system is used by user, guest and admin. User can login and create diet plan and can edit it, also can reach from any device. Guest, also can create diet plan and can edit it but cannot reach from another devices. Expert can confirm or reject the diet plan of users.

Actor: User, Guest, Expert

Precondition: User and expert should create an account from sign up section.

2.2.2 Diet Plan Builder

Summary: Diet plan builder is used by user and guest. Information of user is store in local and in database in servers. But guest’s information is store only in the device.

Actor: User, Guest

Precondition: User and guest must be logged in.

2.2.3 Validation System

Summary: Validation System is used by expert. Expert can confirm or reject the diet plans that created by users.

Actor: Expert

Precondition: Expert must be logged in.

2.2.4 Choose Language

Summary: Choose language is used by user, guest and expert. Language of the program can changeable by user, guest and expert.

Actor: User, Guest, Expert

Precondition: User and guest must be logged in.

1.**USE CASE REALIZATIONS**

**Diet Plan Builder and Nutritional Value Counter**

![diet plan builder]

Figure 3 Project Component of Diet Plan Builder

1. Brief Description of Figure 3

Components of the Diet Plan Builder Project are shown in the Figure 3. All designed systems of the simulation are displayed in the block diagram in the figure. There are three main components of the system which have their own sub-systems.

3.1.1 Sound Design

Sound design module is responsible for all audios which are used in simulation in order to increase the warning of the simulation especially for diet mode. This system includes Reminders Sound, Success Sound.

3.1.2 Gui Design

GUI design is responsible for interaction between the users and the system. There are five sub-systems in this design which are Main Menu, Profile, Calorie Goal, Reminders and My Plate. Main Menu is a start page, participant can register, login and log out from the system. There are two ways the reach profile. First of all, when you sign in profile page shows up and you can change the values for diet plan. Second way is that after created your diet you can tap the symbol of profile after that tap the edit profile. Calorie goal is a section that you decide how much calorie you want to take in a day. Reminders section is to remind times of nutrition with notification. My plate section is of how much calorie that we have for rest of the day.

3.1.3 Database Design

Database design section is to store datasets for our application.

**References**

 \[1\] Apple vs. Android. 2017. Apple vs. Android-A comparative study 2017. \[ONLINE\] Available at: [*https://android.jlelse.eu/apple-vs-android-a-comparative-study-2017-c5799a0a1683*]. \[Accessed 21 November 2018\]

 \[2\] Eclipse (Software). \[ONLINE\] Available at: [*http://www.wikizeroo.net/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvRWNsaXBzZV8oc29mdHdhcmUp*]. \[Accessed 13 December 2018\]

 \[3\] Java (programming language). \[ONLINE\] Available at: [*http://www.wikizeroo.net/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvSmF2YV8ocHJvZ3JhbW1pbmdfbGFuZ3VhZ2Up*]. \[Accessed 13 December 2018\]

1.  **HELP SYSTEM DESIGN**

    1.  **The Start Menu**

 1\) Execute Cankaya Diet

 2\) Sign Up, Login, Company Info selections are available (figure …)

1.  **User Login Menu**

<!-- --

1)  Diyet Listesine Gitmek İçin Tıklayın selection is available

    1.  **Meal Menu**

 **1)**Select Diyet Listesine Gitmek İçin Tıklayın button from User Login Menu

1.  **Diyet Listesine Gitmek Için Tıklayın Menu**

<!-- --

1)  Sabah Kahvaltısı, Ara öğün, Öğle Yemeği, Ara öğün, Akşam Yemeği, Expert SEç selections are available.

    1.  **Foods Menu**

 **1)**Foods that are added to database selections are available

1.  **Choose an Expert Menu**

 **1)**Expert that are added to database selections are available

1.  **Sign Up Page**

 1\) Select Sign up button from Start Menu

 2\) Username, Password, E-mail sections are available to filled by user

1.  **Login Page**

<!-- --

1)  Select Login button from Start Menu

2)  Username, Password sections are available

    1.  **Company Information Page**

<!-- --

1)  Select Company Info button from Start Menu

<!-- --

6.  **Test Plan**

    1.  **Introduction**

        1.  **Version Control**

 **Table 3 Version Control**

  **Version No**   **Description of Changes**   **Date**
  ---------------- ---------------------------- --------------
  1.0              First Version                May 12, 2019
  2.0              Second Version               Jun 10, 2019

1.  **Overview **

The use case of Simulacrum: Simulated Virtual Reality for Emergency Medical Intervention in Battle Field Conditions’ system users namely participant and admin which had been determined in SRS document will be tested.

1.  **Scope **

This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.

1.  **Terminology**

  **Acronym**   **Definition**
  ------------- --------------------------------
  GUI           Graphical User Interface (GUI)
  LOG           Login
  SU            Sign Up
  CI            Company Info

1.  **Features to be Tested**

 This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.

1.  **Graphical User Interface (GUI)**

 In project, graphical user interface components are used. The GUI part is divided into three parts which are Main Menu, Login and Sign up. Every part of the GUI also includes smaller parts. GUI part includes testing of the functions of GUI components which are used in the project such as button, text, etc.

1.  **Login**

 This part includes test cases and test plan of User login and expert login. Login includes username, password. It will be expected from user or expert to fill these textboxes correctly and then click login button.

1.  **Sign up**

 This part includes test cases and test plan of User Sign up. In this section, user shall fill usernae, password and e-mail.

1.  **Exit Criteria **

-   100% of the test cases are executed

-   91% of the test cases passed

-   All High test case passed

    1.  **TEST DESIGN SPECIFICATIONS **

        1.  **Graphical User Interface (GUI) **

            1.  **Sub features to be tested**

                1.  **Sign Up Button (GUI.SU\_BTN)**

 User can register to system with sign up button. After sign up button is pressed, Username, password and email textboxes are displayed to be filled by user.

6.  1.  2.  3.  4.  1.  1.  1.  2.  **Login Button(GUI.LOG\_BTN)**

 User can login to system with login button. After login button is pressed, Username and password textboxes are displayed to be filled by user.

 Expert have to login to the system by entering his username and password for being able to accept or deny diet list of user.

 Userhave to login to the system by entering his username and password to select foods and make a diet list.

6.  1.  2.  3.  4.  1.  1.  1.  2.  3.  **Company Info Button (GUI.CI\_BTN)**

 User can see programmers of this application with Company Info button.

6.  1.  2.  3.  4.  1.  1.  1.  2.  3.  4.  **Diyet Listesine Gitmek İçin Tıklayın Button(GUI.DLG\_BTN)**

 User can see meal list with Diyet Listesine Gitmek İçin Tıklayın button.

6.  1.  2.  3.  4.  1.  1.  1.  2.  3.  4.  5.  **Meal Buttons(GUI.ML\_BTN)**

 User can select foods that what he wants with Meal Buttons. These meal buttons are Sabah Kahvaltısı, Ara öğün, öğle yemeği, ara öğün, akşam yemeği.

1.  **Confirmation Button (GUI.CON\_BTN)**

 Expert can accept or deny diet list of user with Confirmation Button.

1.  **Onayla Button (GUI.ONA\_BTN)**

 Expert can accept diet list of user with Onayla Button.

1.  **Reddet Button (GUI.RED\_BTN)**

 Expert can deny diet list of user with Reddet Button.

1.  **Test Cases**

 **Table 2 Test Cases**

  **TC ID**        **Priority**   **Scenario Description**
  ---------------- -------------- ---------------------------------------------------------------------------
  GUI.SU\_BTN.01   L              Select”Sign Up” button. After selecting, register page will be displayed.

 **Table 3 Test Cases**

  **TC ID**         **Priority**   **Scenario Description**
  ----------------- -------------- ------------------------------
  GUI.LOG\_BTN.01   L              Enter a valid Expert name
  GUI.LOG\_BTN.02   L              Enter a valid Username
  GUI.LOG\_BTN.03   L              Enter a valid Password
  GUI.LOG\_BTN.04   L              Enter an invalid Expert name
  GUI.LOG\_BTN.05   L              Enter an invalid Username
  GUI.LOG\_BTN.06   L              Enter an invalid password

 **Table 4 Test Cases**

  **TC ID**        **Priority**   **Scenario Description**
  ---------------- -------------- ----------------------------------------------------------------------------------------------------------------
  GUI.CI\_BTN.01   L              Select company information button. After selecting, application will be showed programmers of application info

 **Table 5 Test Cases**

  **TC ID**         **Priority**   **Scenario Description**
  ----------------- -------------- ------------------------------------------------------------------------------------------------
  GUI.DLG\_BTN.01   L              Select Diyet Listesine Gitmek İçin Tıklayın button. After selecting, meal list will be showed.

 **Table 6 Test Cases**

  **TC ID**        **Priority**   **Scenario Description**
  ---------------- -------------- -----------------------------------------------------------------------------
  GUI.ML\_BTN.01   H              Select any of meal button. After selecting, a list of foods will be showed.

 **Table 7 Test Cases**

  **TC ID**         **Priority**   **Scenario Description**
  ----------------- -------------- -------------------------------------------------------------------------------------
  GUI.ONA\_BTN.01   H              Select Onayla button. After selecting diet list of user will be accepted by expert.

 **Table 8 Test Cases**

  **TC ID**         **Priority**   **Scenario Description**
  ----------------- -------------- -----------------------------------------------------------------------------------
  GUI.RED\_BTN.01   H              Select Reddet button. After selecting diet list of user will be denied by expert.

1.  **Detailed Test Cases**

    1.  **GUI.SU\_BTN.01**

 **Table 9 GUI.SU\_BTN.01**

  **TC\_ID**                  GUI.SU\_BTN.01
  --------------------------- --------------------------------------------
  **Purpose**                 Register the system correctly.
  **Priority**                L
  **Estimated Time Needed**   1 Minutes
  **Dependency**              Application is started
  **Setup**                   Application should install on mobile phone
  **Cleanup**                 Go back to previous page

6.  **GUI.LOG\_BTN.01**

 **Table 10 GUI.LOG\_BTN.01**

  **TC\_ID**                  GUI.LOG\_BTN.01
  --------------------------- -----------------------------------------------------------------------------
  **Purpose**                 Login the system with username and password or expert username and password
  **Priority**                L
  **Estimated Time Needed**   1 Minutes
  **Dependency**              Selecting “Login” button which occurs in main menu.
  **Setup**                   An expert user or an user should be created
  **Cleanup**                 Go to previous page

6.  **GUI.CI\_BTN.01 **

 **Table 11 GUI.CI\_BTN.01 **

  **TC\_ID**                  GUI.CI\_BTN.01
  --------------------------- -------------------------------------------------------------------
  **Purpose**                 See programmers of application
  **Priority**                L
  **Estimated Time Needed**   1 Minutes
  **Dependency**              Selecting “Company Information” button which occurs in main menu.
  **Setup**                   Company information must be filled by programmer
  **Cleanup**                 Go to previous page

6.  **GUI.DLG\_BTN.01**

 **Table 12 GUI.DLG\_BTN.01**

  **TC\_ID**                  GUI.DLG\_BTN.01
  --------------------------- ------------------------------------------------------------------------------------
  **Purpose**                 See meals
  **Priority**                L
  **Estimated Time Needed**   1 Minutes
  **Dependency**              Selecting “Diyet Listesine Gitmek İçin Tıklayın” button which occurs in main menu.
  **Setup**                   Meals of day should be listed.
  **Cleanup**                 Go to previous page

6.  **GUI.ML\_BTN.01**

 **Table 13 GUI.ML\_BTN.01**

  **TC\_ID**                  GUI.ML\_BTN.01
  --------------------------- ---------------------------------------------------------------
  **Purpose**                 See foods that will be eaten by users
  **Priority**                H
  **Estimated Time Needed**   1 Minutes
  **Dependency**              Selecting any “Meal Button” button which occurs in main menu.
  **Setup**                   Meals of day should be listed.
  **Cleanup**                 Go to previous page

6.  **GUI.ONA\_BTN.01**

 **Table 14 GUI.ONA\_BTN.01**

  **TC\_ID**                  GUI.ONA\_BTN.01
  --------------------------- -------------------------------------------------------
  **Purpose**                 Confirmation of diet list created by users
  **Priority**                H
  **Estimated Time Needed**   1 Minutes
  **Dependency**              Expert should decide that diet list is good for users
  **Setup**                   -
  **Cleanup**                 Go to previous page

6.  **GUI.RED\_BTN.01**

 **Table 15 GUI.RED\_BTN.01**

  **TC\_ID**                  GUI.RED\_BTN.01
  --------------------------- ------------------------------------------------------
  **Purpose**                 Rejection of diet list created by users
  **Priority**                H
  **Estimated Time Needed**   1 Minutes
  **Dependency**              Expert should decide that diet list is bad for users
  **Setup**                   -
  **Cleanup**                 Create another diet list.

6.  **Test Results**

    1.  **Individual test results**

 **Table 16 Individual Test Results**

  **TC ID**         **Priority**   **Date Run**   **Run By**       **Result**   **Explanation**
  ----------------- -------------- -------------- ---------------- ------------ ----------------------------------------------
  GUI.LOG\_BTN.01   L              15.05.2019     BURAK ALIM       Pass         Expert login
  GUI.SU\_BTN.01    L              15.05.2019     BERKE EREN       Pass         User sign up
  GUI.LOG\_BTN.01   L              15.05.2019     BERKE EREN       Pass         User login
  GUI.DLG\_BTN.01   L              15.05.2019     BERKE EREN       Pass         User sees meal list
  GUI.ML\_BTN.01    H              15.05.2019     BERKE EREN       Pass         User chooses food for diet list
  GUI.RED\_BTN.01   H              15.05.2019     BURAK ALIM       Pass         Expert denied diet list
  GUI.DLG\_BTN.01   L              15.05.2019     BURAK ALIM       Pass         User sees meal list
  GUI.ML\_BTN.01    H              15.05.2019     BURAK ALIM       Pass         User chooses food for diet list
  GUI.ONA\_BTN.01   H              15.05.2019     BURAK ALIM       Pass         Expert accepts diet list
  GUI.CI\_BTN.01    L              15.05.2019     FURKAN ELBASAN   Failed       Programmer does not add company information.
  GUI.CI\_BTN.01    L              15.05.2019     FURKAN ELBASAN   Pass         User sees programmers of application

1.  **Summary of test results**

 **Table 17 Test Results**

  Priority   Number of TCs   Executed   Passed
  ---------- --------------- ---------- --------
  H          4               4          4
  L          7               7          6
  Total      11              11         10

1.  **Conclusion**

This section includes the test results of the project “Diet Plan Builder And Nutritional Value Counter”. The test cases are implemented and 91% of the test cases are completed successfully. Software development activities are completed within the anticipated cost. Current stage of the project is available to use.

7.  **Conclusion**

This document includes wide information about our project that titled as “Diet Plan Builder and Nutritional Value Counter”. We plan to use Android with version above 5. Also, we plan to use Android Studio.

To develop project, first of all, we have made a lot of research about Android Technology, its usage area and similar projects. We have analyzed the similar projects, and tried to understand what features have made them effective. We have gained a lot of information about Android Technology and how to develop a project that includes Android Technology products. After research part, we have received requirements from a representative of General Staff. Upon these requirements, a SRS document is prepared. After requirements are specified, design of the developing product are prepared and this design is explained in a SDD document. During this period, we have chosen our development methodology, designed the architecture of the product and to present the product to the customer, we have developed a basic prototype of the project.

  [waterfall-model.jpg]: media/image1.jpeg{width="5.885416666666667in" height="3.3958333333333335in"}
  [Project Diagram.jpg]: media/image2.jpeg{width="6.3in" height="4.107638888888889in"}
  [diet plan builder]: media/image3.jpeg{width="3.8645833333333335in" height="3.84375in"}
  [*https://android.jlelse.eu/apple-vs-android-a-comparative-study-2017-c5799a0a1683*]: https://android.jlelse.eu/apple-vs-android-a-comparative-study-2017-c5799a0a1683
  [*http://www.wikizeroo.net/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvRWNsaXBzZV8oc29mdHdhcmUp*]: http://www.wikizeroo.net/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvRWNsaXBzZV8oc29mdHdhcmUp
  [*http://www.wikizeroo.net/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvSmF2YV8ocHJvZ3JhbW1pbmdfbGFuZ3VhZ2Up*]: http://www.wikizeroo.net/index.php?q=aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvSmF2YV8ocHJvZ3JhbW1pbmdfbGFuZ3VhZ2Up

