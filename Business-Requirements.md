# **Business Requirement**

To create an app that sends push notifications to phone throughout the day to remind users to reach their fitness goals. The app will have a tracking system where they can input and review their fitness journeys.

# **Use Cases**
**UC1. log fitness data into a tracker**
* Actor: Liam/other users
* Flow
  * Liam/users opens the app
  * You can view, input, and review fitness goals
  * can enter progress into our goals and challenges
  * progress is stored in system
* Frequency of use: can be used at any time to input data
* Priority: High
* Functional Requirements: 
* > [FR1 - input workout data](https://github.com/torasaur26/CS690-FinalProject/issues/1)
* > [FR2 - data is logged accurately](https://github.com/torasaur26/CS690-FinalProject/issues/7)
* Nonfunctional Requirements: 
* > [NFR1 - Stores data securely](https://github.com/paul-kuttiya/CS690-FinalProject/issues/4)
* > [NFR2 - minimal response time to update](https://github.com/torasaur26/CS690-FinalProject/issues/11)
***

**UC2. push reminders to the user to remember their challenges, goals, and to input tracking**
* Actor: Liam/other users
* Flow
  * Liam/users opens the app
  * Liam sets personal goals challenges
  * Liam enters a scheduled time to get reminder to track data IF it has not been inputted
* Frequency of use: reminders get sent out at set time(s).
* Priority: Medium
* Functional Requirements: 
* > [FR3 - set goals and challenges](https://github.com/torasaur26/CS690-FinalProject/issues/2)
* > [FR4 - inputting correct fitness data](https://github.com/torasaur26/CS690-FinalProject/issues/9)
* > [FR5 - system shall send push notifications](https://github.com/torasaur26/CS690-FinalProject/issues/10)
* Nonfunctional Requirements: 
* > [NFR3 - send out reminders within a scheduled time](https://github.com/torasaur26/CS690-FinalProject/issues/2)
* > [NFR4 - work offline](https://github.com/torasaur26/CS690-FinalProject/issues/12)
***

***
 
**UC3. review progress and see visuals to completion**
* Actor: Liam/other users
* Flow
  * Liam/users opens the app
  * Users select "view progress"
  * app shows fitness goals tracked and shows what still needs to be done to reach goals.
  * can review current and past progress
* Frequency of use: can be used at any time to input data
* Priority: Medium
* Functional Requirements: 
* > [FR6 - view progress bar on system](https://github.com/torasaur26/CS690-FinalProject/issues/3)
* > [FR7 - store goals and have easy to read tracker](https://github.com/torasaur26/CS690-FinalProject/issues/8)
* Nonfunctional Requirements: 
* > [NFR5 - quick updates to visuals](https://github.com/torasaur26/CS690-FinalProject/issues/6)
* > [NFR6 - accessibly on different devices](https://github.com/torasaur26/CS690-FinalProject/issues/13)
***

# **Constraints**
Console Project using .NET version 8