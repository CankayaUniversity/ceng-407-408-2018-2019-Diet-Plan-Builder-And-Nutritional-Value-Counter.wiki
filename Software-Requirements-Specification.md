**Software Requirements Specification**

> **List of Figures**
>
> Figure 1 Structure of Waterfall

1.  []{#_Toc534631060 .anchor}**INTRODUCTION**

    1.  []{#_Toc534631061 .anchor}Purpose

> The purpose of this document is describing the application which is called Diet Plan Builder and Calorie Counter. Purpose of this application is to make a diet program with calculating calories of foods for people that wants to eat healthy. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. Moreover, the SRS document explains how participants interact with the application. This document explains how concerns of the stakeholders are met.

1.  []{#_Toc534631062 .anchor}Scope of Project

> Nearly all human beings know that they should eat healthy things but they don’t know how to do it properly. Also, maybe they know what to eat but don’t know how much. In addition to these, generally in hospitals, doctors give diet program that wrote on a paper and sometimes this paper would lose. Applications solve lost diet program but there are not much of them to give solution to other problems. The project has become necessary to develop due to lack of these applications.
>
> Diet Plan Builder and Calorie Counter aims to design “Making Diet Program with Calories of foods” as a standalone application. To reach more people we chose android operating systems instead of iOS operating system \[1\]. This operating system allows the participants to interact with application more easily. These interactions occurs by choosing making a diet planner in application or see nutritional values of foods using their fingers Apart from planning diet and seeing nutritional values of foods, this application also includes an expert page so doctors check the diet and make sure it is healthy. This project creates opportunities such as frequent repeating, easier access, efficient cost etc.
>
> There are three actors in the application which are participant, expert and admin. Participant can choose Make a Diet or Nutritional Values tabs in application. Make a Diet section is going to using for making a diet with specifications. Nutritional Values section is for see nutritional values of foods. Another actor is expert. It can change diets. Last actor is admin. Admin have permission that can add or remove experts.

1.  []{#_Toc534631063 .anchor}Glossary

  > **Term**       > **Definition**
  ---------------- -----------------------------------------------------------------------------------------------------------------------------------------
  > Participant    > The user who interacts with the application. Generally persons that want to know nutritional values of foods and want to eat healthy.
  > Admin          > Person that decide about experts.
  > Expert         > Persons that check diet plans. Generally dieticians.
  > Stakeholders   > Any person who has contribution in the project.
  > Android        > Operating system that generally used for mobile phones.\[1\]

1.  []{#_Toc534631064 .anchor}References

> \[1\] Apple vs. Android. 2017. Apple vs. Android-A comparative study 2017. \[ONLINE\] Available at: [*https://android.jlelse.eu/apple-vs-android-a-comparative-study-2017-c5799a0a1683*]. \[Accessed 21 November 2018\]

1.  []{#_Toc534631065 .anchor}Overview of the Document

> The second part of the document describes functionalities of the Diet Plan Builder and Calorie Counter. Informal requirements are described and it is a context for technical requirement specification in the Requirement Specification chapter.
>
> Requirement Specification chapter is written for software developers and details of the functionality of the application are described in technical terms.
>
> Both of the sections describe the functionalities of the same product. However, it is described differently because they are intended for different audiences.

1.  []{#_Toc534631066 .anchor}**OVERALLDESCRIPTION**

    1.  []{#_Toc534631067 .anchor}Product Perspective

> Diet Plan Builder and Calorie Counter is an application that has 2 purposes. They are making diet plan and show nutritional values of foods. The project divided into two parts: make a diet mode and nutritional values mode.
>
> Make a diet mode had 2 segments. One of that is choosing category of food and the other one is choosing foods that participant doesn’t want to eat. Nutritional values mode has no segment. It just lists foods and their nutritional values.

1.  []{#_Toc534631068 .anchor}**Development Methodology**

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

1.  []{#_Toc534631069 .anchor}User Characteristic

<!-- -->

1.  []{#_Toc534631070 .anchor}**Participants**

    1.  Participant must read and understand Turkish language due to simulation language is Turkish.

    2.  Participant must know how to use mobile phone with touch screen.

<!-- -->

1.  []{#_Toc534631071 .anchor}

2.  []{#_Toc534631072 .anchor}**Admin**

    1.  Admin must read and understand Turkish language due to simulation language is Turkish.

    2.  Admin must know how to use a computer.

3.  []{#_Toc534631073 .anchor}**Expert**

> 2.2.3.1. Expert must be a dietician.
>
> 2.2.3.2. Expert must read and understand English language due to application language is English.
>
> 2.3.3.3. Expert must to know how to use mobile phone with touch screen.

1.  []{#_Toc534631074 .anchor}**REQUIREMENTSSPECIFICATION**

    1.  []{#_Toc534631075 .anchor}External Interface Requirements

<!-- -->

1.  []{#_Toc534631076 .anchor}***User Interfaces***

> The user interface will be worked on Android.

1.  []{#_Toc534631077 .anchor}***Hardware Interfaces***

> The application needs a mobile phone that has touch screen.

1.  []{#_Toc534631078 .anchor}***Software Interfaces***

> The application needs Android Studio and MySQL software.

1.  []{#_Toc534631079 .anchor}***Communications Interfaces***

> There are no external communications interface requirements.

1.  []{#_Toc534631080 .anchor}Functional Requirements

> []{#_Toc534631081 .anchor}**3.2.1. Profile Management Use Case**

***Use Case:***

-   User Login

-   Expert Login

-   Sign Up

***Diagram:***

![]

**Figure 2 Profile Management Use Case**

***BriefDescription:***

In Profile Management diagram explains the basic operations which is related to entering system of user, guest and expert. User, Guest and Expert are able to use the following function: Log Off, Choose Language and Sign Up. Except those, User able to also use User Login function, Guest able to also use Guest Login function and Expert able to also use Expert Login function.When User, Guest or Expert choose to choose language, they can use different languages.

***Initial Step by Step Description:***

1.  Guest would start system without login

2.  []{#_Hlk531884408 .anchor}User would start to the system with password

3.  Expert would start to system with password.

4.  Guest, User and Expert can choosel anguage.

5.  Guest, User and Expert can exit from the system with Log Off.

6.  Guest, User and Expert can choose languages.

> []{#_Toc534631082 .anchor}**3.2.2. User andGuest Menu Use Case**

***Use Case:***

-   Choose Nutrition

-   Choose Food

-   Diet Plan

-   Log Off

-   Confirm

***Diagram:***

![][1]

**Figure 3 User And Guest Login Menu Use Case**

***BriefDescription:***

Figure shows User and Guest login menu use case diagram. When User and Guess entered choose nutrition, they choose the mode of nutrition. Then User and Guess can execute function of choose food. Once and for all, the diet plan created for user and guess.

***Initial Step by Step Description:***

1.  User started system with password.

2.  Guess started system without password.

3.  User and Guest would choose nutrition.

4.  User andGuess would choose food with the calories of meal.

5.  User and Guess can view menu in diet plan.

6.  User and Guess can confirm.

> []{#_Toc534631083 .anchor}**3.2.3. ExpertLoginUse Case**

***Use Case:***

-   Members List

-   Log Off

-   Check

***Diagram:***

![][2]

**Figure 4 Expert Login Use Case**

***BriefDescription:***

Figure shows Expert login menu use case diagram. After User and Guest has approved the diet plan, expert can view diet plan on the members list. When expert view diet plan, she/he can reject or confirm. Once and for all, Expert can check the diet plans.

***Initial Step By StepDescription:***

1.  Expert started system with password.

2.  Expert view the diet menu in members list.

3.  Expert can choose reject or confirm.

4.  Expert can use check and log off.

    1.  []{#_Toc534631084 .anchor}Performance Requirement

Program should run smoothly and stable in the device, the minimum system requirements are as following;

1.  Android2.3orlater

2.  512 MB of RAM

3.  Also an Internet Connection is needed

> []{#_Toc534631085 .anchor}3.4 Software System attributes
>
> []{#_Toc534631086 .anchor}**3.4.1. Portability**

Program can be run in any android devices that provides the minimum system requirements. Also with the membership system, all information of the member is reachable by user with using username and password from any device.

> []{#_Toc534631087 .anchor}**3.4.2. Performance**

Creating of a diet program can be done in seconds. It requires fast processing of dataset and fast synchronization with the programs interface.

> []{#_Toc534631088 .anchor}**3.4.3. Usability**

Creation of the diet program be able to done according to be compatible with different nutritional styles like kethogenic etc...

[]{#page16 .anchor}

> []{#_Toc534631089 .anchor}**3.4.4. Adaptability**

Program should be able to handle the situation if user changes his/her mind and wants to change nutrition style that will be using in building of the diet program.

> []{#_Toc534631090 .anchor}**3.4.5. Scalability**

Program will already process a huge dataset in seconds. There is an overloading situation cannot be come up.

> []{#_Toc534631091 .anchor}3.5 Safety Requirement

Program provides an expert approval system to confirm the created diet plan. It saves users from the health problems that can be emerging from using an incompatible diet plan.

  [*https://android.jlelse.eu/apple-vs-android-a-comparative-study-2017-c5799a0a1683*]: https://android.jlelse.eu/apple-vs-android-a-comparative-study-2017-c5799a0a1683
  [waterfall-model.jpg]: media/image1.jpeg{width="5.885416666666667in" height="3.3958333333333335in"}
  []: media/image2.jpeg{width="6.291666666666667in" height="4.708333333333333in"}
  [1]: media/image3.jpeg{width="4.354166666666667in" height="3.2083333333333335in"}
  [2]: media/image4.jpeg{width="3.75in" height="4.302083333333333in"}
