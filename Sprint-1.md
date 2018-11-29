**Goals:**

Our first goal for sprint 1 is to complete the continuous integration process and set up the front and back end in order to get our skill up and running. This is an obvious goal, but still necessary to point out. As for our skill, we want to create the basic structure of the calendar function, which is creating and adding to a To-Do list. After the list is created, Alexa should be able to play back each thing that was put on our To-Do list. This list should be kept in a databank in order to be saved and not deleted once the session is over. Of course with all this, we hope to gain more understanding of the alexa developer console, aws, and developing code to further build our skill. 

**User Story Summary (Goal):**

The user is able to open the skill and the skill will welcome the user and tell the user the current date. The user can tell the skill to add a To-Do to a certain list that corresponds to a day of the week that they want to add it to. The user can then ask what To-Dos they have on a certain day of the week.

**Updates along the way:**
* Travis-ci file is added to the repository 
* sonarqube is included
* Launch request works
* Alexa understands what wants to be added to to-do list
* Database is connected to skill

**Troubles along the way:**
* Access/connecting to the database has become a larger problem than we expected. 
Without database we are unable to save what was added to the to-do list after the session is over.
* Database wont store the to-do with a Weekday key like we expected->finding solution to storing the to-do

**Idea for databank connection solution:**
* Look at Lieblingsfarbe code since this is already set up to connect to a database. 
* See if we are missing any settings in aws console->connection seems to work correctly, no longer get error "cannot create table"

**User Story Summary (Actual):**

The user opens the skill using the invocation command "Alexa calendar companion". They are greated with our welcome message: "Hallo. Ich bin dein persönlicher Calendar Companion. Mit mir kannst du deinen persönlichen Kalender erstellen und managen. Möchtest du ein ToDo, oder einen Termin hinzufügen?". The user says that they want to add a To-Do: "füge einkaufen am Dienstag ein" for example, but unfortunately the skill has a problem trying to the fulfill the request and closes.

**Current State:**

The skill understands the user when they say the command of adding something to a specific To-Do List. We see this when we test the skill through the developer console. The skill goes to the "AddToDoOnWeekDayHandler" when the trigger command "füge einkaufen am Montag ein" is called. The problem lies when trying to add the To-Do to the database. We get this error when testing the json input from the developer console: "Caused by: com.amazonaws.services.dynamodbv2.model.AmazonDynamoDBException: The provided key element does not match the schema (Service: AmazonDynamoDBv2; Status Code: 400; Error Code: ValidationException; Request ID: CO4UD5K46CJPRB0D4DFIAHFC67VV4KQNSO5AEMVJF66Q9ASUAAJG)".
We are still looking into how to insert a To-Do with a "Weekday" key. This will be our first priority for Sprint 2.