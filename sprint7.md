# Summary for week 7

## Antoine

This week, my two main tasks where to resolve bugs the app has. The first bug happened when trying to create a simulation with a wrong IP and port that resulted in the app freezing for a long time. After a deep investigation, I figured out that the function provided by mavsdk was taking a very long time before timing out which resulted in the main thread being frozen. To solve this, I implement a solution that used coroutines and thread to timeout this process after 3 seconds. This required few lines of code but familiarising myself with multithreading and the entire drone related code base took way more than the 3 hours I had planned for the task. As a result, I did some overtime to try and see if there is an easy solution to solving the second bug that results in the deletion of the local firebase changes when the app is hard closed. I found little information about this issue on the official documentation expect that the firebase should support such operations. After stumbling upon a GitHub issue regarding the same problem, it seems that the issue is solvable but I will have to discuss with Jonas who is more familiar than me with Firebase to properly understand how to implement the solution.
Finally, I did almost all my work on the Thursday with was a bit late to have the time to discuss with my teammates on how to solve some of my issues. 

## Gabriel (Scrum Master)

## Loïc 

This week, I first had to make possible for unlogged users to access the shared mapping missions and launch them. I took me some time because I hadn’t worked much on the authentication part of the code and I had to understand it. It was finally not very complicated changes, but I also had a problem with a setting of Firebase which I had to change and I took me some time to see that the error came from there and not from my code.
Then, I wanted to make the app usable in offline mode. We thought that it would just be some minor changes, but there are quite many things to do and it would be some work for more than 1 person/ more than 1 week. Therefore I read the documentation and thought about how to separate it instead of starting coding since there was too much.

## Jonas

## José 

## Nicolas 

## Overall team