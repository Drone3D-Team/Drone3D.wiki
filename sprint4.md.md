# Summary for week 4

## Antoine

This week, I implemented a mapping mission creator that takes as input a starting point, a mapping parallelogram and the projected camera images length/width and generates the list of coordinates where the drone should take photos. Through my conversation with Jonas Vautherin, he gave me the formula used to computed the projected images using the camera properties provided by the drone API. An issue I found is that all our computations assume we work with meters but the activities will get coordinates on the map in LatLong. The next steps should be to access the camera properties of the drone and convert the latLong to meters to compute the mapping mission and then convert back the points in latLong. Those steps could be implemented as a service that will ask the drone provider the camera specific values, do the conversion of latLong to meters and return a latLong mapping mission.

## Gabriel

I first started a major review of the codebase, cleaning up small things that were left at the start of the project as we were discovering Android and Kotlin.
I took me some time but what really consumed my time was fixing tests of the ToastHandler such that it works on the CI. Furthermore, I discovered that Toast would not be shown on the CI device if another toast was already there.

I then started implementing a class holding live data of the drone. Likewise, I inspired a lot of the Fly2Find project, but convert the Drone class from an object/singleton model to a service model provided by Hilt.
This made testing a lot easier.

I underestimated the time of my tasks as I didn't take into account the time I would take to debug the CI testing.
So I spend my 8 hours on my first two tasks and could not work on my third one.

## Loïc (Scrum Master)
This week, I first refactored the code I wrote last week by creating 2 new classes, one to draw a mapping mission on the map and another one that serves as utility class for the map with only the method to zoom on the mission for the moment. I made this refactoring to have a better structure and logical separation and also because I thought that it would simplify the writing of tests, which wasn't really the case. So I also spent quite a lot of time trying to write tests and finally had to remove them because I didn't find a way to test these methods individually (and I thought that it would be easier to test them later on, after finishing my second task) since they had to do with the drawing on the map.

The second task was to create a new activity to show the missions on the map when we launch them from the selection activity. It wasn't very hard, but it still took me some time to understand how the selection activity was implemented and how to pass custom object from an activity to another by implementing the parcelable interface. I also had some difficulties with the testing and hilt, since I hadn't used it a lot for the moment.

I underestimated the work a lot, especially the testing which was the part that took me most of the time.

## Jonas

This week, I was assigned the UI of mapping mission creation. As I was starting I realized the extent of the task which was not doable in 8 hours. So we agreed that I should instead create the UI to save the mission once it was created and then link it to the activity that creates the mission. As it was my first non trivial activity creation I had some difficulties with the constraints. Once the implementation was done I had some difficulties to merge the branches, indeed some major changes in the file organization had been done since the creation of the branches. Which resulted in no auto-merging, it was also the first time I had to merge branches mannually. It took me some times and trials to sort it out but I think I finally succeded. I assigned to my self the study how to split the task we had to delay for the next week.

## José

I did the testing of the LocationPermissionManager used in ItineraryCreateActivity. The main problem was that the permissions were given as soon as the tests started. I tried to find a way to remove those permissions and find why they were given at launch but I found nothing successful. Then I tried to create tests that would test the methods even if the permission was already given. At the end, I was able to achieve 80% coverage but I took me a lot more time than expected because I try many different things to find a way to make it work.

## Nicolas 

I first modified the function who connects a simulation to allow for the connection of a drone. That took me a bit more time than I thought it would, but I didn't meet any problem.
Then I began to implement the activity who shows the drone on the map while it is in mission. I based myself on MapActivity.kt from Fly2Find, and removed all unnecessary elements while adapting it to our project. It took a bit more time than I thought and then I met some problems while writing the tests that I couldn't fix. Near the end of the sprint, Gabriel pushed some heavy modifications of the DroneData implementation, and as I based my work on it to get the informations of the drone, I choose to stop myself here rather that adapt my implementation again because I had already done a lot of work on the activity and didn't have time to adapt the whole class before the end of the sprint.

## Overall team
During this sprint, many improvements were added to the activities that deal with the map. We can now draw a mapping mission on the map by clicking on it, we can have access to the location of the user, we can create a mapping mission (partially, still some work to do) and we started to implement the activity where we can see the drone on the map. The codebase was also a bit refactored, which will make our code more robust and easier to use in the future. Some improvements were also made with the creation of the mapping missions by understanding where we should take the photos to have a good rendering and starting to implement it.