# Summary for week 9

## Antoine

With Loïc, we again worked on downloading the offline map. After lots of trials and errors, we figured out that downloading too big of a map lead to a crash of the application even thought the max tile count exception was never thrown. After this bug was resolved, linking the UI with the MapSaver was not very hard but testing was more of an issue. We each managed to test our parts individually, with Loïc testing the UI and myself testing the MapSaver. However, they seemed to be concurrency issues with Cirrus CI that lead to errors in the test when they where both launched at the same time as they where both physically downloading maps as we did not manage to mock MapSaver due to the fact that the API for OfflineRegion does not provide any constructor. As a result, we decided to remove the MapSaverTest class I wrote and rely on the UI tests to also test the backend. 
My secondary task was to modify the drone's flight path for it not to take pictures while it is making his U-turn. This implied a huge modification on the entire app so I made a draft PR and we decided with Jonas to refactor the entire code base for the next sprint.
Solving all those bugs and making the test work took me much more time than expected for a total of 14h. On the good side, this sprint task really added something valuable to the app which is great.

## Gabriel
This week I started by fixing the issue where the drone was getting stuck after the first mission.
I realized that it was the PX4 security that disarm the drone automatically after a while if it was armed without taking off.
The weird part is that it is taking off, just too late. So I think the simulation is too slow or something like that.
I refactored the code to be easier to read and added a user feedback in case the drone was disarmed before taking off.
From my testings, if it fails, trying again works.

I lost a lot of time waiting for the simulations to run, so I spent more time than expected as each hypothesis needed 20 mins to be tested.

I then attempt to get the video steam of the drone (again). I started by searching the web to find a library that did not use C code. I found IJKPlayer, but it could not receive rtsp streams.
I then attempt to build VLC lib myself with the NDK 22. But after 45 mins of compilation, it failed and as I have no idea how the C part works, I went back to searching.
I found exoplayer that seemed great. As it is the "new" player for android after ijkplayer. But it couldn't decode rtsp streams either.
BUT! I found in the issues that I was not the only looking for rtsp on exoplayer and someone even made a fork and added its own implementation of rtsp (which is not merged with main for some reasons)
I pulled it and compiled it myself and... it worked !
I expected to spend 5 hours on the part, and I was right to expect that much. It was a real roller coaster.

## Loïc 

With Antoine, we worked on the offline map again. We had to link the UI with the actual method to save/delete the offline regions and display them on screen in the RecyclerView. We had a few bugs in our implementation from last week that took us quite a long time to correct. The testing was also pretty hard, since we couldn’t mock the «backend» since the offline regions from Mapbox don’t have a public constructor and can only be created through the Manager. Therefore, we decided to test everything through the UI, using our real implementation as well instead of testing them independently. We achieved a high coverage, but it took us way more time than expected and we had to implement a few less features than we wanted, which we will do during next sprint.

In general, I am happy with the code we provided, which is clear and modular in my opinion and which was merged on time, but we worked way more than expected and our time estimate was very bad.

## Jonas 

I defined and implemented a weatherService that provides a weather report about a given location. After some online search, I chose to use OpenWeather. I implemented the interface using this API. I created a hilt module to link them. Nicolas used my weather service to warn the user if the meteo isn't good enough to fly. I helped him for a few details. I'm satisfied with sprint, my time estimation were correct. 

## José

I tried to fetch the photos taken by the drone. I had two options to achieve their, either I access the FTP server of the drone and download the photos from there or I get a list of the photos as CaptureInfo of the camera and then download the photo from a URL. I did not find how I could do the first options because MAVsdk did not have a function that allows me to download a file. For the second option, I tried to implement some of it and test it but for some reason, it seems that no photo was taken by the drone. After some hours of trying to fix it. I asked help from Jonas Vautherin who gave me an example were he takes a photo and can get it and that works for him. I did not have time to try this method as I got it yesterday night.

## Nicolas (Scrum Master)

I corrected a bug crashing the application when opening a non-empty mission while no drone was connected. Then I used the work of Jonas to implement a warning for the user when the weather is dangerous to fly the drone, and created an activity giving more details about the weather to the user. My time estimation for this sprint was correct.

## Overall team

This sprint we were able to finish a lot of improvements on our app. Finishing the access to the offline map, creating some support to get information on the weather, and correcting some bugs.