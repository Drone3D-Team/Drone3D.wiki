# Summary for week 11

## Antoine (Scrum Master)

This sprint was centerer around cleaning the code and solving diverse bugs that remained in the application. As a result, I was assigned to solving 3 bugs for this sprint. The first 2 bugs were relatively easy to solve and greatly improved the usability of the application such as an auto-search in the mapping mission search bar and an auto signup/login when for the user to login as soon as the password is entered. The third bug was a bit tougher to solve and was causing the app to forget the users locally saved mapping mission when the app was hard-reset. Solving it only required a single line of code at the right place but making the tests pass with this modification was a whole other issue.  Thanks to trial and error and the joint help of Gabriel and Jonas, we managed to close this issue properly. Overall, I spent a little less time than my 8 hours but I am very happy with the usability changes my bug solving had.

## Gabriel
I started the week by creating the picture view activity but I had trouble testing it as the remote simulator works once every weeks and the local simulator cannot take pictures.

I then made a big code cleanup and fixed a lot of typos, styles issues, lint warnings... I also made a whole project reformat.

## Loïc 
During this sprint, I worked on the frontend and redesigned most of the UI to make it look better. I spent most of my time on the activities that are the most important and needed the most rework. I also cleaned/refactored some of the xml files (by using constraints instead of hard-coded values, using styles to avoid copy-pasting and have more robust code) but hadn't enough time to clean everything. I also corrected a small bug with the weather information.
I'm happy with the final result of the frontend of the app. However, I would have liked to have a bit more time to make the code even more robust and change some small details that would make the app look even better.

## Jonas 

This week I started by the last setp needed to improve the flow of the app. I created a direct link between mission creation and actvity to launch the mission. I had a few surprises with the tests, so it took more time than expected. Then I added a maximal size the area to map. I updated the readme to explain more about the app. I did a second PR about the readme at the end of the sprint to add screenshot I had to wait on the UI refactor to take them. Finally I helped Antoine to fix the database bug. I then took some extra time to fix all know the bugs of the app with the help of Gabriel and Antoine. So this last sprint sum up the project, time consuming but thrilling.

## José

I had to fix a bug were the connect/disconnect drone button on the main menu switches is position with manage offline map. I was able to fix it easily. Then I finished the tests for DronePhotos so that we could use this service to create an activity that displays the photos. I wanted to do a 3D reconstruction with the drone photos but there was a problem with the camera angle which was too high and I still didn't a correct angle that works well.

## Nicolas

I first corrected a small bug stopping the drone from going far from the user if it was simulated, because it could be counter productive to have a simulated drone stopped while the simulated drone is not necessarilly far from the drone.
Then I changed the home icon on the MissionInProgressActivity.
Finally I created a logo for our app.
Overall the time was well estimated, but creating the logo took me less time than I thought it would.

## Overall team
This week tasks were all centered around increasing the usability of the app and its look. This involved great modifications in the UI as well as well as solving the remaining bugs in the application. Furthermore, we also added the possibility for the user to see few of the pictures taken by the drone. Those changes had a consequent impact on the app's look and usability and we now feel that we have a great app to presents. Each member of the team managed to finish his tasks in time which is great knowing how much outside work they have at the end of this semester.