# Summary for week 2

## Antoine
I worked jointly with Jonas on the implementation of the firebase storage system. We figured out that the local storage could easily be enabled in firebase while keeping the same interface as with remote storage. The database can be accessed through a repository that does the interface making it easier to test or change the underlying implementation later on.

## Gabriel
I started by removing the back button in register and login UI to use the android button. I then attempted to add Hilt in the project as it would simplify testing combined with Mockito.
I followed some tutorials, so I did not have many problems on the setup itself. Then I used Hilt to migrate the AuthenticationService into a module such that it became very easy to implement the logic of the register and login UIs.
When I started writing the tests, I faced some issues with the dependencies. I struggled to find a working Mockito for android (I had to use mockito-android... but at the time, I didn't know that) I also got a hard time figuring out 
how to create mocked Tasks to return to the mocked AuthenticationService.
So I spend more time than expected on Hilt managing the dependencies and on the implementation on the login and register logic. Mostly spent on testing.

## Loïc
I spent much time trying to fix the map code so that it works on the CI system and I could push my code from last week. I had to learn more about git secrets and how to hide private api keys on github. Then I also had to understand better how cirrus worked because I had to add a script to get and use the private key before building the project. I had way more problems than I expected and I clearly underestimated the work. However, I now understand better how the build and the CI works, which might be useful for the future. After that, I started to read Mapbox’s documentation to learn how to add markers on the map but I didn’t have time to implement it.

## Jonas (Scrum Master)
I implemented the firebase database of MappingMission in the form of a DAO. Once again, I have underestimated the time needed do test it. Even if the tests are passing in local this is not the case on cirrus, but since I already spent 10h+ this week, I'll keep working on that task next week.

## José
I created the UI that displays the list of mapping missions. I tried to look at how to implement a search bar with a search function but it seemed a bit complicated and I would need more time for this. I also looked at how to show the current location of the user on the map but I did not have enough time to implement it.

## Nicolas
I studied how to use the simulator given by Jonas Vautherin to emulate drones.
After this, I tried do see how I could transmit instructions from our application to the simulator, and I met a problem : to do that I had to basically implement the totality of a drone system.
I looked at the Fly2Find Project to see how they did this, and it was based on so much other files that I couldn't just take their system and adapt it to our project. This task is just too big and has to be split in multiple subtasks, so I began a subtask, connecting a simulation to the app (so without thinking about the instructions yet), but didn't have time to finish it.

## Overall team
The team did two major advancements this sprint by having a functional map and having resolved how to deal with local storage. We started to look at the drone part and we have now a clearer view of how to split it in multiple tasks. Having hilt set up will hopefully accelerate tests creation. Once again we have unfinished tasks, which is a sign that we are still learning to estimate the time needed for a task.