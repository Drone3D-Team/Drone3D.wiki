# Summary for week 9

## Antoine

## Gabriel

## Loïc 

With Antoine, we worked on the offline map again. We had to link the UI with the actual method to save/delete the offline regions and display them on screen in the RecyclerView. We had a few bugs in our implementation from last week that took us quite a long time to correct. The testing was also pretty hard, since we couldn’t mock the «backend» since the offline regions from Mapbox don’t have a public constructor and can only be created through the Manager. Therefore, we decided to test everything through the UI, using our real implementation as well instead of testing them independently. We achieved a high coverage, but it took us way more time than expected and we had to implement a few less features than we wanted, which we will do during next sprint.

In general, I am happy with the code we provided, which is clear and modular in my opinion and which was merged on time, but we worked way more than expected and our time estimate was very bad.

## Jonas 

I defined and implemented a weatherService that provides a weather report about a given location. After some online search, I chose to use OpenWeather. I implemented the interface using this API. I created a hilt module to link them. Nicolas used my weather service to warn the user if the meteo isn't good enough to fly. I helped him for a few details. I'm satisfied with sprint, my time estimation were correct. 

## José

## Nicolas (Scrum Master)

I corrected a bug crashing the application when oppening a non-empty mission while no drone was connected. Then I used the work of Jonas to implement a warning for the user when the weather is dangerous to fly the drone, and created an activity giving more details about the weather to the user. My time estimation for this sprint was correct.

## Overall team