## 9/17
- Initial App Build.
  - Nothing more than a blank screen that says COIVD Tracking.
  - This should provide a good base to build off of.
- Finished the data standard for universal entry.
  - Our COVID-19 Tracking app deals with data from an ever expanding pool of data sources. In order to properly analyse all this incoming data we need to have a singular format that all data is in.
  - See data_standard.md for more info.
## 9/22
- Created the instagram_parser.py file.
  - This should read in the directory of the instagram data and generate a list of UniversalEntry.
  - instagram_parser.py supports reading:
    * instagram_like
    * instagram_direct_message
    * instagram_group_message
- Created a simple mockup of our idea for the UI \
![](https://raw.githubusercontent.com/TrackSpike/COVID-Tracking/master/app_mockup_capture_v1.png)
## 9/25
- Submitted SRS.
  - Wrote section 2 and helped on section 3 on SRS.
## 9/29
- Created Algo V1
  - Ranks the users based on the sum(simple weight - timeDecay). \
![Algo V1 Results](https://raw.githubusercontent.com/TrackSpike/COVID-Tracking/master/mock_data/AlgoPics/v1_log.png)\
Y Axis is the log score, X Axis is the rank.
## 10/6
- Created Algo V2
  - Small improvements from V1 due to more accurate time decay.
  - Decay is now log based, which is similar to the method used in the paper. \
![Algo V2 Results](https://raw.githubusercontent.com/TrackSpike/COVID-Tracking/master/mock_data/AlgoPics/v2_dif.png)\
Red is V1 Blue is V2
## 10/13
- Created the snapchat_parser.py file.
  - This should read in the directory of the snapchat data and generate a list of UniversalEntry.
  - snapchat_parser.py supports reading:
    * snapchat_got_image
    * snapchat_got_video
    * snapchat_got_other
    * snapchat_sent_image
    * snapchat_sent_video
    * snapchat_sent_other
## 10/20
- Added the algorithm to dart code.
  - Just call the calculate method with the json data as a parameter.
  - The method will return Map<String, double> that represent users and their scores.
## 10/22
- Added a UniversalEntry class.
  - This is used to represent the UniversalEntry type that is read in from a json file.
  - It can be created from the default constructor `UniversalEntry(this.source, this.person, this.time, this.type);` or using the `UniversalEntry.fromJson` method that creates it directly from a json element.
- Glued a lot of parts together and created a calculate button to launch everything.
## 10/25
- Added level classifying.
  - Right now the classification is just based on a percentage of the score.
  - While this is *fine* for a first iteration, a better algorithm would improve it a lot.
  - Maybe some sort of AI solution?
- Added an AlgoResult class.
  - This should improve code readability and conciseness.
  - This essentially replaces the `Map<String, dynamic>` that was used elsewhere to represent the same type. \
    `AlgoResult(this.name, this.score, this.level);`
## Tue 10/27
- Added list view when clicking on a pyramid level.
  - Now clicking on a level in the pyramid directs you to a new page contained in **people_list_page.dart**.
  - This new page contains a list view of the people in the level.
  - The constructor for the page widget is modular to allow for one class to work for all levels. This is accomplished by passing the people array, title, and accent color in. `PeopleListPage(this.people, this.title, this.accentColor);`
- Created the PyramidLayer class to modularize the layer creation code.
  - This increases the conciseness and readability of the **pyramid_page.dart** file.
  - The PyramidLayer takes in the level, title, number of people, width, accentColor, and function to perform on click. \
    `PyramidLayer(this.level, this.title, this.number, this.width, this.accentColor, this.onClick);`
- Added the anonymise.py file.
  - A big issue we run into when presenting or sharing the results is privacy. By nature this data can be very sensitive and it would be unprofessional to share it. That being said the best data is real data, and mock data would require too much work to properly utilize.
  - anonymise takes in a json file containing out UniversalEntry data and hashes the usernames. This keeps the integrity of the data but hides the sensitive data.
- Added a popup when data is successfully uploaded.
## Fri 10/30
- Added the Edit Weights page.
  - The weights have always been read in from a json file that was included in the assets folder. Now the app generates a list from the json folder for the user to see.
  - Clicking on a weight in the list creates a popup that allows you to drag a slider to change the value.
  - Editing a weight creates a new json file called **custom_weights.json** in the application documents directory. This allows us to revert back to the default weights.
- Added a reset button to the weights page.
  - Like mentioned above this takes advantage of the custom weights list and the default list bundled with the assets.
  - When clicked the button simply deletes the custom weights file (if it exists) and then updates the state to redraw the widget tree.
## Wed 11/3
- Added two parser objects, InstagramParser and Snapchat Parser.
  - When **format** is called these objects take in a path to a directory or file with data and output a list of our **UniversalEntry** data type.
  - Both of these inherit from the abstract Parser class. This should allow for more flexibility when creating a parser system.
  - Both are direct conversions from the python files so they should work, but more testing will be required when the rest of the parser system gets implemented.
## Thur 11/5
- Cached algo result into a file **lastCalculatedAlgo.json**
  - The result is stored in the platform ambiguous Application Document Directory.
  - This is similar to the design we used to store uploaded data.
- Merged the pyramid_page and display_page.
  - Both pages had very little information to show, so it made sense to combine them.
  - Now if there is a cached version of the algo results it will display automatically on the display page.
- Added animations to changing pages on the bottom navigation bar.
  - It now uses the **Ease In** animation type
- Removed some small errors that came when importing Sultans welcome screen app.

## Sat 11/14
- Integration of a proper parsing system.
  - Previously the parsing of data from the downloaded json files to our Universal Entry format was done in python.
  - Now that code has been moved over and a UI has been built around it.
  - The actual parsing is done in InstagramParser and SnapchatParser, both of which extend the Parser object. This allows more modular approach to the parsing UI. 
  - Two buttons have been added, one for uploading snapchat and one for uploading instagram data. when clicked they create a new parser object, then call open file picker to pick a directory. From there appendEntries is called, which parses the data then loads, appends and saves the new data to *lastUploadedData.json*.
  - This system should provide modularity going forward, allowing us to easily add new data sources.
- Data source List 
  - It is a little confusing to not know what data you have uploaded already. To counteract that I made a list view that shows which sources you have already uploaded. 
  - This list updates dynamically when you add more data. It also includes a trash can icon to delete data but it is not implemented yet. \
![](https://github.com/TrackSpike/COVID-Tracking/blob/master/mock_data/AlgoPics/data_souces_screenshot.png?raw=true) 
- Bug Fixes
  - Moved file picker functionality into data upload page. This improves the flow of the program, no need for a whole new page.
  - Canceling file picker would crash app. Returning null would crash the app, now it checks for null and just returns early if the user didn't pick anything.  

## 11/17
- Quick bug fix.
  - There was an issue if the uploaded data was *null* not empty. 
  - This was only seen by first time users so I didn't catch it initially.
  - The fix was easy, just using a ternary operator to check for null, and returning 0.

## 11/24
- Added Facebook Parser Skeleton.
  - We decided to add another data source and picked Facebook.
  - Because the parsing system uses a Parser interface it was very easy to add the skeleton.
  - All I did was create a new class that implements the interface then added a button to the upload screen.
  - I was unable to implement the parser because I do not use Facebook so my account had no data in it.

## 11/28
- Added result graph.
  - Added a result graph that shows a graph similar to the python version, but inside the app.
  - This was done using the [charts_flutter](https://pub.dev/packages/charts_flutter) package.
  - The color of the points corresponds to the level and is used from the **PyramidPage** class.

## 1/25
- Implemented and Integrated Custom K-Means Algorithm
  - K Means clustering is used to determine groups of objects, in our case we will use it to look for logarithmic groups in the resulting contact graph.
  - K Means is an NP-Hard level solution and multiple ways exist. A library for Dart (the language we are using) exists but only handles 2D graphs. While our result looks 2D it is really just 1D. The only axis that matters is the score. Because of this it felt silly to use the library so I implemented my own that will handle 1D.
  - I read about several different approaches to solving the issue and decided on the following algorithm:
  1. pick K random points
  2. identify inputs close to each point
  3. calculate mean of each cluster
  4. redo identify step with new mean
  5. repeat until step 4 does not change classification
  6. score iteration based on variation and sum.
  7. repeat x times
  8. return best result.

  - This was a fairly complex algorithm that had many opportunities to go haywire. Because of this one of the first things was to create a small unit test that uses an already solved example that I can check off of. I then could run this throughout to test if I was introducing errors. After that I integrated the algorithm to the main code base.

`void main() { 
  test("Check for similar k-means results.", () { 
    List<double> x = [4.0, 4.1, 4.2, -50, 200.2, 200.4, 200.9, 5, 100, 102]; 
    x.sort(); 
    int k = 4; 
    expect(kMeansCluster(k, x), [0, 1, 1, 1, 1, 2, 2, 3, 3, 3]); 
  }); `

## 2/18
- Still working on Emotion judging.
  - Uses a neural network to attempt to judge emotion for each entry.
  - Using a pretrained network trained on imbd reviews.
  - Code is built around tensor-flow lite models.
  - The model is working but still needs more testing and to be implemented.

## 2/19
- Finished writing some tests for the neural network.
  - The tests now run on an integration testing framework, I wanted to run it on the unit testing framework but that proved to be too difficult to load assets remotely.
  - I ran some tests on the model, it still needs some work but the base is there.
Here are some of the tests I ran:
![](https://raw.githubusercontent.com/TrackSpike/COVID-Tracking/master/demo.png)

## 3/11
- Created the settings page to act as a link to the help page and the weights page.
- Created a wrapper library for Shared Preferences.
  - Previously Shared Preferences was async, which caused issues rendering in real time for the widgets.
  - This wrapper class takes advantage of some of the cool language features of dart to cache a version of Shared Prefs to ensure non-async behavior for both reading and writing to Shared Prefs.

## 3/14
- Added serval new toggles built on Shared Prefs.
  - "Use NN" toggles whether the emotion algorithm is used to help assist the scoring process. This is helpful for seeing the impact of the algorithm.
  - "Presentation Mode" puts the app into presentation mode, which hides the names of users to ensure user privacy during presentations.
  - "Use Log Scaling" toggles whether or not the graph should scale linearly or logarithmically. 
- Added the ability to delete data sources.
  - This was initially filed as a bug, but turns out it was just never completed last semester.

## 3/15
- Removed old globals code.
- Removed old welcome screen code.
- Added the ability to exclude names from algorithm.

## 3/16
- Added a log view option. This allows you to toggle either log or linear display for the ego network graph.

# 3/23
- Moved the upload page to a new button that is located on the display page. This should help the user navigate better through the application. It also should do a good job at categorizing the app into distinct areas, Algorithm, CDC guidelines, Location, Settings.
- Removed the welcome screen.
- Small fix to ensure highlighting on tabs.

# 3/25
- Helped teja and moved images to the correct folder.

# 4/11
- Cleaned up code on the upload page.
- Improved error catching for the algorithm.

# 4/14
- Added a button and file for the share results feature. This should give Victoria a good place to start.

# 4/15
- Finally fixed the low data algorithm bug. It had to do with Dart's firstWhere method, and calling that on an array with no data in it. It was failing silently. Dart has a new "null safety" feature similar to typescript, that would be something interesting to look into for the next project.

# 4/20
- Added the time based calculation. It allows you to essentially go back in time with a date selector and see your ego network at that time.
- Utilized the new time feature to create the animated graph with 4 years of social media data in there. 
- The animation uses mat plot lib and pandas to animate.
- Time based is off by default and can be turned on by a switch in the settings.

# 4/23
- Added the framework for displaying the location data as a listview in flutter. 

# 4/26
- Bug fix (another "null" issue). Was fixed by checking for both "empty" and "null".

# 4/27
- Recorded demo and made slides.