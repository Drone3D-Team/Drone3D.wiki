# Summary for week 5

## Antoine (Scrum Master)

This week, I had to connect the drone with the mapping mission builder. To build a mapping mission we need to know what is the dimension of the projected image to the ground. This dimension depends on the height of the flight as well as on diverse camera properties such as its focal length. Before, those properties had to be hardcoded but they are know provided by the drone thanks to a new MAVSdk version uploaded by Jonas Vauterin. From those values and using formulas provided by Pix4D we can than compute the dimension of the projected image.
My task was in itself not very long to code but testing it took more time than expected. After we find a solution with Loïc to convert LatLng to a 2D mapping, we will finally have a fully functional mapping mission module.

## Gabriel

I started by adding new LiveData to DroneData that provide more informations about the camera, it went flowless.
I then reworked the MappingMissionSelection activity such that it uses RecyclerView. At first I though it would be easy, but I was sure I would stumbled apon an issue. 
Which I did so the estimated time was right. I struggled to understand how the adpater exactely showed views and the fix was just by setting a layout manager to the recycler view.

After that, my help was needed and we changed my scrum tasks such that I helped Nicolas refactoring the DroneService and setting up tests.
I also helped Antoine with Hilt and how to write tests for Hilt services.

## Loïc 

This week, I first linked the activity which shows a mission and the one that Nicolas was creating which shows a drone on a map. For that, I had to check that a drone was connected and if it was the case activate a button to launch the other activity.
Then, I had to find a solution to transform lat/lng coordinates into 2D to bind the creation of mapping missions on the map and the code from Antoine which plans where all the photos should be taken. We thought that this wouldn’t be a big concern and that there should exist good way to do it, but in practice, this was way harder than expected, because there exists no isometric mapping from a sphere to a 2D plane. I read many articles about different projections (Equirectangular projection, Universal Transverse Mercator (UTM), …) but didn’t find anything really easy to use and implement. The UTM seems to be the most common, but I didn’t find libraries implementing it and it seems quite complicated. Furthermore, it doesn’t directly map to a 2D plane, it maps to different zones and if we have to compute distances between 2 different zones, we would have to remap the points, which is not really convenient.

I didn’t have any issue with my first task and was able to test quite easily now that I’m a bit more used to doing it. However, I thought that the second task would be easy, which wasn’t the case and I spent most of my time reading articles, without finding a solution that I found good.

## Jonas

I started by adjusting the Firebase database access rules that allow everyone to read and write to the database by default. Then I finished implementing the link between creating and saving a mapping mission. Finally, I spent some time building an architecture for the mission creation user interface. As Fly2Find had very similar functionality, I ended up refactoring and adapting their design to our project. I went further than I had planned in my task by starting to implement it. I will continue and test it next week.

## José

This week, I had to create a search bar for the mapping missions. I started by adding a searchView to the activity. Then I used to use firebase queries to retrieve only the missions that I wanted and showed them to the user. The problem I had is that the queries give me all the missions instead of only those requested. I still could not find why it does that.

## Nicolas 

I began by finishing the class I couldn't finish last sprint, and it took me more time than I thought it would. Then I changed the way the function checking wether a drone is connected or not to remove a variable that we could avoid.
I had problems when writing the tests for both of these tasks, and Gabriel did a lot of work to help me, and passed after me on the function checking if the drone is connected to upgrade it a bit more.
I finally reorganised the file strings.xml to make it easier to read and to find the needed string when writing a function.

## Overall team

Overall, this week was very focused on the backend of the application and worked hard on it this week. Gabriel was a great help for debugging tests and explaining the Hilt interface. We have gained reactiveness on communications and now when someone has an issue, the team is very reactive to help it. For next week, we hope to be able to let the user create a mapping mission on the map by dragging points which will mark a big milestone in the app development.