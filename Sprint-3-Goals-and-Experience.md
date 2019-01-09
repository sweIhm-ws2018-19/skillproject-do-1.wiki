**Goals:**

* The main goal will be to have the master branch of our code always functioning so it is ready to be turned in.
* We will be working on the Calendar API code from Google.
* Another small goal is to add the ability to edit the To-Dos that exist 

* We also want to improve our measures in sonarqube, especially test coverage. Code smells could also be significantly improved. The top goal here would be to pass the quality gate in sonarcloud

**Updates along the way:**

* Google has code for its calendar API. We have put this into our code, but we are still unsure if this works in our code or not. The difficult part though will be connecting it to the Alexa Console.

Update: The authorization page to connect a google calendar account to the code works, but is still not connected to the Alexa front end

* With our testing we found out that the code sometimes calls the GetToDoOnWeekDay class even when the utterance does not match this class. For example, we write "Am Mittwoch muss ich joggen gehen", which should call the AddToDo class and Alexa replies with the GetToDo class answer "Du hast am Mittwoch nichts vor". Since Mitja wrote this part of the code, he is looking into it. 

Update: The umlauts seem to have confused the console. In the JSON file we used Umlauts and we suspect that this somehow messed up the front end when compiled.

* Editing To-Dos is still giving us problems, but we added the ability to delete all To-Dos on a certain day

* Test Coverage was increased to 43.4% and Code Smells decreased to 35 (23 of them minor)