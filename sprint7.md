# Summary for week 7

## Antoine

This week, my two main tasks where to resolve bugs the app has. The first bug happened when trying to create a simulation with a wrong IP and port that resulted in the app freezing for a long time. After a deep investigation, I figured out that the function provided by mavsdk was taking a very long time before timing out which resulted in the main thread being frozen. To solve this, I implement a solution that used coroutines and thread to timeout this process after 3 seconds. This required few lines of code but familiarising myself with multithreading and the entire drone related code base took way more than the 3 hours I had planned for the task. As a result, I did some overtime to try and see if there is an easy solution to solving the second bug that results in the deletion of the local firebase changes when the app is hard closed. I found little information about this issue on the official documentation expect that the firebase should support such operations. After stumbling upon a GitHub issue regarding the same problem, it seems that the issue is solvable but I will have to discuss with Jonas who is more familiar than me with Firebase to properly understand how to implement the solution.
Finally, I did almost all my work on the Thursday with was a bit late to have the time to discuss with my teammates on how to solve some of my issues. 

## Gabriel (Scrum Master)
This week, I decided to work of the drone and polish everything to have a working simulated drone. (We cannot test it on a real drone as we have none)
I started rather quickely by fixing the Activity opening but then faced my first issue: the video input could not be read by android.
I started by adding the VLC android lib but after a some time working on it, I discovered that android provided C libraries. But the shared library as the same name for every versions of it.
And VLC uses version 21 while mavsdk (the drone library) uses version 22. So they are to my knowledge completely incompatible.

I decided to disable the video for now and find a valid rtsp stream interpreter library later.

I then realized that the drone executor was not dispatching the missions correctly, so I wrote an indenpendent worksheet to test if the procedure was correct.
And it was, the same code made the drone executor worked on an independent project.
So I could not finish my task and will continue it next week to explore this issue.

## Loïc 

This week, I first had to make possible for unlogged users to access the shared mapping missions and launch them. I took me some time because I hadn’t worked much on the authentication part of the code and I had to understand it. It was finally not very complicated changes, but I also had a problem with a setting of Firebase which I had to change and I took me some time to see that the error came from there and not from my code.
Then, I wanted to make the app usable in offline mode. We thought that it would just be some minor changes, but there are quite many things to do and it would be some work for more than 1 person/ more than 1 week. Therefore I read the documentation and thought about how to separate it instead of starting coding since there was too much.

## Jonas

This week my two tasks were to keep searching a solution for a the bug of non-dragable points on mapbox and to give feedback to the user when he saves a mission. 
For the first one thanks to Bastien, who explained to me that the manager with the objects we wanted to drag had to be the last one instantiated, I was able to fix this bug with only two more hours instead of the planned four.
For the second task, I had a feedback when the user save a mission to be more intuitive. To display a toast when the mission is save with success, I had to modifiy to the firebase interface for mapping mission. I also added an automatic return to the porevious activity when the mission is saved. I had quite a few difficulty testing this return before to find a way to test it. I chose to return to the mapping mission creation instead of the main activity as it is more intuitive to me. I had to refractor firebase implementation to please code climate as well. With all this unexpected sub tasks, I had to spend two more hours than planned, but it was perfect since my other task left me a two hours gap in my planning.

## José

I had to first implement the location service. I inspired myself from the sweng LocationService done during the project. I had to copy some elements of it, change it to Kotlin, adapt to what we need and create tests. I didn't had any major problem except having to inform myself a bit more about hilt. Then I had to use this service to zoom to the user location in the map and allow the drone to go back to the user. It went much faster than expected because everything was already set up to use the location service.

## Nicolas 
This week I first corrected a bug allowing any user to delete any mapping mission. I didn't met any problem, but I couldn't merge my pr because I only added 4 lines of code, and one of them could not be tested, so I decided to push all my work at the same time.
Then I worked on a way to stop the MissionInProgressActivity once the drone is back to the launch or the user after having finished the mission or when a button is pressed. It was hard, and I had a lot of help from Gabriel to write the tests, and because of a headache had to write a test on friday morning to have enough coverage to create a PR.

## Overall team

Overall, we did a great job but are facing some issues that block some features. We will work on them and provide a great app soon.