Goals: 
1. Our main goal for Sprint 2 is to get the main feature of our skill to work, which is to save To-Dos in a list for each day of the week.  

2. Another goal is to have good test coverage in Sonarqube using Mockito to test the handlers.

3. When this basic skill is finished we will add a calendar to the skill in order to fulfill the name of the skill "Calendar Companion".

4. A smaller goal is to improve the help section of the skill. Since the skill is not that complex, the help section just tells the user how to add To-Do to their list. When more parts of the skill are added, we also have to axpand the help section.

Ideas for Goals:
* In order to fulfill goal 1, we need a better understanding of the database. Our mistake from the last Sprint was that we underestimated the difficulty of connecting the database to our code. We tried saving too many keys/columns into the database and what we have learned is that the Dynamo Database is not a typical database, but more of a map with **one** key and **one** value. In order to store each To-Do in its correct day of the week, we believe we need a separate table for each day of the week (7) and when the user says the day, then the To-Do would be stored in the correct table. Then when the user wants to hear their To-Dos for a specific day, the whole table for that day would be called and read out.

* For goal 3, we are initially thinking that we will use a calendar API to connect to our skill. We have to see if we have this capability and the rights, since we had trouble sending a GET request to get the date to be said in the last Sprint. An initial search shows that Google has a calendar API, but we have to see if it is similiar to the Google Maps API where you have to put in credit card information in order to use it. If this is the case, then we will look into other services.
If the calendar API becomes too difficult or is not possible with our rights, then we will expand the To-Do skill by being able to delete To-Dos and editing them.

**Extras:**
Compare where we stand with other projects https://sonarcloud.io/organizations/sweihmws2018-19/projects

**User Stories:**

When the user opens up the skill they are greated with today's date. If they have already saved some To-Dos to their list, they can instantly hear them when they give the command. If they need to add more to their list, they can continue to add more To-Dos (one at a time) into different lists as they wish. After they have accomplished something they can start the skill and delete the To-Do from its list.

**Updates along the way:**

* Created a new table in the database that allowed us to have a sort key in order to connect a To-Do with a weekday
<img width="301" alt="sprint2 tablepic" src="https://user-images.githubusercontent.com/43847296/49865749-0e6bba00-fe06-11e8-9e3d-f5c533fb2672.PNG">

* Adding To-Dos to database works

* When testing our skill with the Alexa Developer Console we do not get a Json Input and just get this message "Skill I/O is available only for speech requests to skills you have created." Because of this it is harder to figure out why the code does not work -> Found error in Json file, corrected error, but still get same problem with the ADC

* All functions of To-Do work (Adding, hearing and deleting)

* All handlers have test classes -> Do not know how to test our DynamoDBAccess class

* Google API Console is connected to Alexa Developer Console in the ACCOUNT LINKING bar. Authorization grant type Auth Code Grant was chosen.