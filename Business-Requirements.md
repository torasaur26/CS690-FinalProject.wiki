# **Business Requirement**

To create an app that sends push notifications to phone throughout the day to remind users to reach their fitness goals. The app will have a tracking system where why can input and review their fitness journeys.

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

***

**UC2. push reminders to the user to remember their challenges, goals, and to input tracking**
* Actor: Liam/other users
* Flow
  * Liam/users opens the app
  * Liam sets personal goals challenges
  * Liam enters a scheduled time to get reminder to track data IF it has not been inputted
* Frequency of use: reminders get sent out at set time(s).
*Priority: Medium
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

***

# **Issues**
1. UC1 - log fitness data into a tracker
* > FR1. Liam shall be able to input workout data
* > FR2. The system and Liam/users shall ensure data is accurate and logged under the correct date.

2. UC2 - push reminders to the user to remember their challenges, goals, and to input tracking
* > FR1. Liam shall set fitness goals and challenges
* > FR2. Liam shall input correct workout information in set goals
* > FR3. The system shall send push notifications if Liam forgets to log a workout.

3. UC3 - review progress and see visuals to completion
* > FR1. Liam shall view progress on app in order to keep accountability
* > FR2. The app shall store goals and have an accurate and easy to read tracker for users

1. NFR1 - log fitness data into a tracker
* > The system shall store workout data securely to prevent data loss
* > The system shall have a minimal response time for efficiency

2. NFR2 - push reminders to the user to remember their challenges, goals, and to input tracking
* > The system shall send out reminder at or within a few minutes of the scheduled time
* > The app shall work even if user is offline/not connected to the internet

3. NFR3 - review progress and see visuals to completion
* > The system shall update progress visuals quickly after being logged
* > The app shall be accessible on different screen sizes and devices

