# Summary for week 8

## Antoine

This week, I worked on with Loïc on the offline map management. I worked on the interface with MapBox offline manager that allows us to manage the downloaded offline maps. This implemented interface now allows an activity to download and delete a region as well as see the remaining offline space (counted in tiles). I did not manage to test my part as it required a MapBoxMap that I could not mock because it is a final class provided by MapBox. As a result, we decided with Loïc to wait for us to finish the implementation of the activities and use them to test the components.
In retrospective, it was a good week of work, I spend the estimated time and managed not to get stuck.


## Gabriel
I spent my estimated 3 hours on improving the mission execution system. But I was not happy with the result as it was not using RxJava well. So I decided with my scrum master to spend more time polishing the system rather than rushing it and having to fix bugs later.
This mean that I could only finish one of my two assigned tasks. But this is for the greater good. 

## Loïc 
This week, we worked together with Antoine on the offline management of the map. For that, we first thought about the overall architecture that we wanted and we planned and divided the work. After that, Antoine worked on the « backend » and the class to save/delete/manage and I worked more on the frontend by creating the UI with all the elements and the layouts. It took me some time to understand well how the constraints worked, but I managed to do everything that I wanted. After that, I created an Adapter and a Holder for the RecyclerView that we wanted to use for the saved regions.

Overall, I was happy with the work of this week. We were able to have a good overall picture of the activity, divide the work well and code quite efficiently. For the time estimate, it took me more or less what I expected.

## Jonas (Scrum Master)
I implemented a parallelogram area and builder using the model provided by GeometryUtils. Then I created a interface to be able to build a mapping mission once the area is drawn. I added buttons to: delete the drawings, switch between flight strategies, hide / show the flightPath, set the fligh height, generate a flight path based on the selected settings and drawn area. I  made custom icons for a few of them. I did everything I could think of to create a great experience for the user. I spend two more hours than planned on this task because, it was very enjoyable to finally link all the parts together and to be able to create a mission. I could have stopped earlier with less functionnality and still complete my tasks, but I wanted to be able to offer a full mission creation experience. I also spend two hours to write down a nice sprint review demo/presentation, to avoid having to create a new one for each sprint. So all together it was a lot of time and work this week, but all went great and I really enjoyed it.

## José
My task was to request for the user location when he launches the app. Initially I thought of implementing it all on the MainActivity but there were some disadvantages. First it would not be trivial to only ask once when the app is launch and also testing the MainActivity would be harder because we would have to mess with the permissions. That's why I decided to create a LocationPermissionService that manages this permission so I can use it everywhere it is need and test it easily. I also looked for services that provide 3d models from photos and found 2 that could work.

## Nicolas 
I first implemented a check to stop the users to start a mission when the drone is too far from it.
I then implemented live datas during the missions to show informations to the user. I based myself on another branch because there were changes in the DroneData and I used it.
Lastly I made some changes in our code based on the review of the assistants.
I met problems because some tests written by other in our group didn't work every time, but nothing more.

## Overall team
This week we had some issues with delays. We all had an important milestone in an other course at the beginning of the week explaining some late PR. We also had Loïc and Antoine working a large feature which require multiple sprints to implement. They divided this feature in smaller task but this smaller tasks don’t stand on their own so it doesn’t make sens to PR them. We also noticed and fixed some non-deterministic tests (depending on latence with the simulation etc) which didn’t helped us on the timing. We are very happy to have completed the creation of mapping mission which is a big step forward. We now need to fix some remaining issues when executing the mission. We had some very promising trial with the simulation. Thanks to this sprint we have core functionalities of the app fully implemented.