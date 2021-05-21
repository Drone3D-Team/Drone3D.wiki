# Summary for week 10

## Antoine

This week I had two main tasks. The first one consisted in providing a default mapping mission if no drone is connected. To build this mapping mission, the camera properties of a default drone where used. The second task was to propagate through all the activities the drone's camera orientation and the drone's altitude. This last task involved changing many activities and tests and took more time than expected to correct all the tests.
 
Overall I properly managed my time but due to a lot of work only managed to create my PR on Thursday.

## Gabriel
I started the week by creating the mission start activity which displays a loading screen when a mission starts.
I did not get any meaningful issues, but I spent a lot more time than expected on the refinement, so I split my second task to have my 8 hours of work for the week.

For the second task, creating an activity that displays some pictures that the drone took once a mission is finished, I focused on the UI itself and I will link it to the pictures service on the next sprint.

## Loïc (Scrum Master)

This week, I first added a dialog to be able to give a name to the offline regions we want to download. It was quite fast to code, but I had some small struggles with the CI. Then, I added a listener on the regions to display them on the map once they are downloaded. I also added a zoom on the mission when we click on them.

My time estimate was pretty good, but I had a bit less time this week to work on the project, so one of my little task couldn’t be done. But it was more a nice-to-have and this is why I chose to do the other tasks first.

## Jonas 

This week, I made a major refactor in the app by changing MappingMission. A MappingMission now stores all the settings to generate the flightpath instead of the actual flightPath, in order to be able to regenerate it based on the drone specifics. I had to change the way the mission are saved, as well as the way they are transfered from the database in the activity that display them before launching. In the mission creation we can have a preview of the path for a default drone if we have no drone connected. Then in itinerary show we regenerate the flightpath either with the connected drone or with a default one. In case of the default drone, we can't  launch the mission. I updated then corresponding tests. Finally I added an edit button to be able to edit a mission and save it as a new one. This part of the plan to improve the flow of the app. The next sprint I’ll create the inverse path. Overall this a great week, we were afraid that this changed would take too much time for two persons, but I ended up being able to complete it in one 6h.


## José

This week I had to implement a service that retrieves photos from the drone. After finding out how to get the capture infos from the drone, I wrote the DronePhotos service. I struggled to write it because I knew nothing to singles, flowables or coroutines and I had to learn them to write it. Then when I had to write the tests, I spent a lot of time trying to figure out how I could correctly check if the returned image was correct. I tried comparing it to some that I saved locally but for some reason, even though they are the same image, they didn't have the same size. I ended up downloading from the image same link that the service uses and comparing the two. I did not have to time to finish testing the other functions.

## Nicolas 

This week I worked on multiple small improvements on the app.
I first updated the display of the visibility distance in WeatherInfoActivity to make the metric change depending on the distance.
Then I added the user location on three activities that didn't have it, and made so that the map could zoom on the user location in OfflineMapActivity.
Finally I made a check to pause the mission if the drone is too far from the user.

## Overall team

This week, we worked on fishing some tasks that were not done in details in some activities and making the app a bit more user-friendly. In that purpose, we also decided to let the user have a preview of the mission he is creating by letting some default values if no drone is connected. We also refactored the app so that the database stores the area and all the data to create a mission instead of the mission themselves, because they depend on the drone and our previous implementation didn't make sense anymore.
We also worked on the activity to fetch and show the photos which is the last important feature we really want to add in our app.