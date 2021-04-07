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

## Jonas

## José

I did the testing of the LocationPermissionManager used in ItineraryCreateActivity. The main problem was that the permissions were given as soon as the tests started. I tried to find a way to remove those permissions and find why they were given at launch but I found nothing successful. Then I tried to create tests that would test the methods even if the permission was already given. At the end, I was able to achieve 80% coverage but I took me a lot more time than expected because I try many different things to find a way to make it work.

## Nicolas 

## Overall team
