# Summary for week 2

## Antoine
I worked jointly with Jonas on the implementation of the firebase storage system. We figured out that the local storage could easily be enabled in firebase while keeping the same interface as with remote storage. The database can be accessed through a repository that does the interface making it easier to test or change the underlying implementation later on.

## Gabriel

## Loïc

## Jonas (Scrum Master)
I implemented the firebase database of MappingMission in the form of a DAO. Once again, I have underestimated the time needed do test it. Even if the tests are passing in local this is not the case on cirrus, but since I already spent 10h+ this week, I'll keep working on that task next week.

## José

## Nicolas
I studied how to use the simulator given by Jonas Vautherin to emulate drones.
After this, I tried do see how I could transmit instructions from our application to the simulator, and I met a problem : to do that I had to basically implement the totality of a drone system.
I looked at the Fly2Find Project to see how they did this, and it was based on so much other files that I couldn't just take their system and adapt it to our project. This task is just too big and has to be split in multiple subtasks, so I began a subtask, connecting a simulation to the app (so without thinking about the instructions yet), but didn't have time to finish it.

## Overall team
The team did two major advancements this sprint by having a functional map and having resolved how to deal with local storage. We started to look at the drone part and we have now a clearer view of how to split it in multiple tasks. Having hilt set up will hopefully accelerate tests creation. Once again we have unfinished tasks, which is a sign that we are still learning to estimate the time needed for a task.