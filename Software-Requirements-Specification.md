# Software Requirements Specification

**List of Figures**

 Figure 1 Structure of Waterfall

**1. INTRODUCTION**

**1.1  Purpose**

 The purpose of this document is describing the application which is called Diet Plan Builder and Calorie Counter. Purpose of this application is to make a diet program with calculating calories of foods for people that wants to eat healthy. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. Moreover, the SRS document explains how participants interact with the application. This document explains how concerns of the stakeholders are met.

**1.2  Scope of Project**

 Nearly all human beings know that they should eat healthy things but they don’t know how to do it properly. Also, maybe they know what to eat but don’t know how much. In addition to these, generally in hospitals, doctors give diet program that wrote on a paper and sometimes this paper would lose. Applications solve lost diet program but there are not much of them to give solution to other problems. The project has become necessary to develop due to lack of these applications.

 Diet Plan Builder and Calorie Counter aims to design “Making Diet Program with Calories of foods” as a standalone application. To reach more people we chose android operating systems instead of iOS operating system \[1\]. This operating system allows the participants to interact with application more easily. These interactions occurs by choosing making a diet planner in application or see nutritional values of foods using their fingers Apart from planning diet and seeing nutritional values of foods, this application also includes an expert page so doctors check the diet and make sure it is healthy. This project creates opportunities such as frequent repeating, easier access, efficient cost etc.

 There are three actors in the application which are participant, expert and admin. Participant can choose Make a Diet or Nutritional Values tabs in application. Make a Diet section is going to using for making a diet with specifications. Nutritional Values section is for see nutritional values of foods. Another actor is expert. It can change diets. Last actor is admin. Admin have permission that can add or remove experts.

**1.3  Glossary**

**\
**

**1.4  References**

 \[1\] Apple vs. Android. 2017. Apple vs. Android-A comparative study 2017. \[ONLINE\] Available at: [*https://android.jlelse.eu/apple-vs-android-a-comparative-study-2017-c5799a0a1683*]. \[Accessed 21 November 2018\]

**1.5  Overview of the Document**

 The second part of the document describes functionalities of the Diet Plan Builder and Calorie Counter. Informal requirements are described and it is a context for technical requirement specification in the Requirement Specification chapter.

 Requirement Specification chapter is written for software developers and details of the functionality of the application are described in technical terms.

 Both of the sections describe the functionalities of the same product. However, it is described differently because they are intended for different audiences.

**2. OVERALLDESCRIPTION**

**2.1  Product Perspective**

 Diet Plan Builder and Calorie Counter is an application that has 2 purposes. They are making diet plan and show nutritional values of foods. The project divided into two parts: make a diet mode and nutritional values mode.

 Make a diet mode had 2 segments. One of that is choosing category of food and the other one is choosing foods that participant doesn’t want to eat. Nutritional values mode has no segment. It just lists foods and their nutritional values.

**2.1.1 Development Methodology**

**There are 12 development models;**

Waterfall Model

Extreme Programming Methodology

Prototype Methodology 

Feature Driven Development

Agile Software Development Methodology 

Joint Application Development Methodology

Rapid Application Development 

Lean Development Methodology

Dynamic System Development Model Methodology 

Rational Unified Process Methodology

Spiral Model 

Scrum Development Methodology

Waterfall Model is very simple and easy to handle according to other development models, that’s why we planning to use Waterfall Model. Waterfall model based on doing the processes into a linear flow with a specified sequence. Also have very important advantages;

**1**. Easy to understand and functional

**2**. Simple enough to handle

**3**. Saves substantially amount of time

**4**. Permits easy testing and analysis

![](https://user-images.githubusercontent.com/33529527/59230420-1bffd200-8be6-11e9-9712-1138cda45389.jpg)

***Figure 1 Structure of Waterfall Model***

**2.2  User Characteristic**



**2.1.1 Participants**

    1.  Participant must read and understand Turkish language due to simulation language is Turkish.

    2.  Participant must know how to use mobile phone with touch screen.



1.  

**2.1.2 Admin**

    1.  Admin must read and understand Turkish language due to simulation language is Turkish.

    2.  Admin must know how to use a computer.

**2.1.3 Expert**

 2.2.3.1. Expert must be a dietician.

 2.2.3.2. Expert must read and understand English language due to application language is English.

 2.3.3.3. Expert must to know how to use mobile phone with touch screen.

**3. REQUIREMENTS SPECIFICATION**

    3.1  External Interface Requirements



***3.1.1 User Interfaces***

 The user interface will be worked on Android.

***3.1.2 Hardware Interfaces***

 The application needs a mobile phone that has touch screen.

***3.1.3 Software Interfaces***

 The application needs Android Studio and MySQL software.

***3.1.4 Communications Interfaces***

 There are no external communications interface requirements.

**3.2  Functional Requirements**

 **3.2.1. Profile Management Use Case**

***Use Case:***

-   User Login

-   Expert Login

-   Sign Up

***Diagram:***

![](https://user-images.githubusercontent.com/33529527/59230874-99781200-8be7-11e9-9692-81f3010a76fa.png)

**Figure 2 Profile Management Use Case**

***Brief Description:***

In Profile Management diagram explains the basic operations which is related to entering system of user, guest and expert. User, Guest and Expert are able to use the following function: Log Off, Choose Language and Sign Up. Except those, User able to also use User Login function, Guest able to also use Guest Login function and Expert able to also use Expert Login function.When User, Guest or Expert choose to choose language, they can use different languages.

***Initial Step by Step Description:***

1.  Guest would start system without login

2.  User would start to the system with password

3.  Expert would start to system with password.

4.  Guest, User and Expert can choosel anguage.

5.  Guest, User and Expert can exit from the system with Log Off.

6.  Guest, User and Expert can choose languages.

 **3.2.2. User and Guest Menu Use Case**

***Use Case:***

-   Choose Nutrition

-   Choose Food

-   Diet Plan

-   Log Off

-   Confirm

***Diagram:***

![](https://user-images.githubusercontent.com/33529527/59230877-9e3cc600-8be7-11e9-901e-3e87cf2a9f0a.png)

**Figure 3 User And Guest Login Menu Use Case**

***Brief Description:***

Figure shows User and Guest login menu use case diagram. When User and Guess entered choose nutrition, they choose the mode of nutrition. Then User and Guess can execute function of choose food. Once and for all, the diet plan created for user and guess.

***Initial Step by Step Description:***

1.  User started system with password.

2.  Guess started system without password.

3.  User and Guest would choose nutrition.

4.  User and Guess would choose food with the calories of meal.

5.  User and Guess can view menu in diet plan.

6.  User and Guess can confirm.

 **3.2.3. ExpertLogin Use Case**

***Use Case:***

-   Members List

-   Log Off

-   Check

***Diagram:***

![](https://user-images.githubusercontent.com/33529527/59230890-a4cb3d80-8be7-11e9-8edf-55086723dff7.png)

**Figure 4 Expert Login Use Case**

***Brief Description:***

Figure shows Expert login menu use case diagram. After User and Guest has approved the diet plan, expert can view diet plan on the members list. When expert view diet plan, she/he can reject or confirm. Once and for all, Expert can check the diet plans.

***Initial Step By Step Description:***

1.  Expert started system with password.

2.  Expert view the diet menu in members list.

3.  Expert can choose reject or confirm.

4.  Expert can use check and log off.

    3.3  Performance Requirement

Program should run smoothly and stable in the device, the minimum system requirements are as following;

1.  Android2.3orlater

2.  512 MB of RAM

3.  Also an Internet Connection is needed

**3.4 Software System attributes**

 **3.4.1. Portability**

Program can be run in any android devices that provides the minimum system requirements. Also with the membership system, all information of the member is reachable by user with using username and password from any device.

 **3.4.2. Performance**

Creating of a diet program can be done in seconds. It requires fast processing of dataset and fast synchronization with the programs interface.

 **3.4.3. Usability**

Creation of the diet program be able to done according to be compatible with different nutritional styles like kethogenic etc...

 **3.4.4. Adaptability**

Program should be able to handle the situation if user changes his/her mind and wants to change nutrition style that will be using in building of the diet program.

 **3.4.5. Scalability**

Program will already process a huge dataset in seconds. There is an overloading situation cannot be come up.

**3.5 Safety Requirement**

Program provides an expert approval system to confirm the created diet plan. It saves users from the health problems that can be emerging from using an incompatible diet plan.

  [*https://android.jlelse.eu/apple-vs-android-a-comparative-study-2017-c5799a0a1683*]: https://android.jlelse.eu/apple-vs-android-a-comparative-study-2017-c5799a0a1683
