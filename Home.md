# Smart Fridge Inventory System (SFIS) Application Wiki
This application is made with the purpose that its users will have an easy way to keep track of what they currently have in their fridge to better enable their grocery decisions and to provide a medium with which shoppers don't have to remember or physically check the state of their fridge when they are getting their groceries. As user needs expand and new ideas are brought forth, this application will provide a variety of features to enable and expand on the original purpose.
On this Wiki page, you can explore the design and overall architecture of this application and its production timeline.

## Description
As of the first iteration, the SFIS application is capable of storing and keeping track of what the user has in their fridge. The user can add items for a provided list which includes the main necessities people, but if the desired item doesn't exist amongst these items the user may also manually define their own item! To ensure that the fridge stays up to date, the user is able to increment and decrement how much of the item is currently in the fridge based on their consumption. 
In the near future, we also plan to provide the user the ability to remove items from the fridge once they have been depleted to prevent excess clutter. In case that the user has a full fridge, no need to scroll through all your items! Simply use our search functionality to easily find what your looking for. Whether you'd like to see as many items as possible at once or you'd prefer an eye-pleasing layout, we've got you covered. Just toggle 'Compressed'/'Expressive' View to your liking. Please look forward to these dynamic features coming to a release in the coming weeks!

### Update (Iteration 2)
The application now provides the complete viewing and item removal functionality as described above. Additionally, users have access to many new features:
- Sorting their items alphabetically or based on how close they are to running out to supplement the search as a means to find what they are looking for more easily. 
- The application is now capable of recording and tracking expiry dates for items and notifies the user when items approach expiry.
- Recording the use's favorite items that they would want to have stocked fully in their fridge to help as a reminder when making their grocery list.
- Creating and exporting a grocery list to take with you to the store analogous to a checklist of sorts.

### Update (Iteration 3)
The application provides some advanced features to really suit the users needs:
- Enabling a smart feature which will automatically deduct the stock of items daily based on user food consumption habits. The user can manually adjust these amounts in case of inconsistencies with the actual fridge which will in turn help the smart feature be more accurate in the future.
- Being able to export certain parts of user data to share your data and also backup your data in case of any unfortunate incidents with the PC currently running the software.
- A settings menu to adapt to user preferences such as:
  - How soon to notify a user when an item approaches expiry
  - Toggling the smart feature
  - Under what threshold should low stock items be placed in the grocery list.
- Being able to see the consumption history which can be useful to track how much you consume, what you eat, and how much you are restocking on a weekly basis. These can aid in making healthier food decisions as well.
- View a variety of recipes and if the current fridge is capable of sufficient in stock of certain ingredients for these recipes to be followed.

## Multi-layered Architecture (Encapsulated in Packages)
### Application Layer 
This package contains the App class ([App.java](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/SFIS/src/appLayer/App.java)) which is responsible for starting up the application and initializing all required Domain and View/Controller objects to produce a working GUI for the user. It also contains the StubbedApp class mainly used to test UI features without worry about integration with the database. Lastly, it contains the ChronoStubbedApp which allows the user to manually move forward the date which is helpful in testing of time-sensitive features such as user history and the smart feature. This package can be found here: [appLayer] (https://github.com/Abdi-F/EECS3311-Group-13/tree/main/SFIS/src/appLayer).


### PresentationLayer
This package is responsible for displaying the application to the user and managing user input by communicating with the domainLayer. In other words, this class is solely responsible for the GUI of this application. This package can be found here: [presentationLayer](https://github.com/Abdi-F/EECS3311-Group-13/tree/main/SFIS/src/presentationLayer). 

*Edit (Iteration 2):* Now has a subpackage called **swingExtensions** which holds many classes that are an extension of the Swing library classes that simplify the creation and usage of Swing objects.

*Edit (Iteration 3):* This layer now uses only 1 window (JFrame) to display its content which is hosted by the AppWindow class. It is a stack-based implementation. Additionally the home page (HomePageWindow class) has been redesigned to be a redirect page consisting of various buttons to access the actual features of the application. The 6 main features are hosted in the following UI classes:
- mainWindow.java (Your Fridge and Groceries)
- FavoritesView.java (Favorited List)
- HistoryView.java (Consumption History)
- SettingsView.java (User Settings/Preferences)
- ExportImportView.java (Data Backup)
- RecipeView.java (Recipe Recommendations)

### PersistenceLayer
The PersistenceLayer package is all about data access and management. Through this layer the app will be able to store data either locally or on the server. This serves 2 main purposes: 
1) User data is stored and fetched locally in order for the app to remember what the user had stored in their fridge previously.
2) A database is built and accessed for data that doesn't pertain specifically to the user. This includes a list of items that an individual can store in their fridge, so the user doesn't need to manually create their own item for each food/drink in their fridge. 

As the application expands, the implementation of these databases will change and their usages will expand. 
In order to facilitate this functionality, the DB Interface ([DB.java](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/SFIS/src/persistenceLayer/DB.java)) is used to abstract calls to the database. The FridgeDatabase ([FridgeDatabase.java](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/SFIS/src/persistenceLayer/FridgeDatabase.java)) and ItemDatabase ([ItemDatabase.java](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/SFIS/src/persistenceLayer/ItemDatabase.java)) implement the functionality to access the fridge items the user owns, and the list of food items available to be added to the fridge, respectively. This package can be found here: [persistenceLayer](https://github.com/Abdi-F/EECS3311-Group-13/tree/main/SFIS/src/persistenceLayer).

*Edit (Iteration 3):* This layer is now split into [Name]StubDB and [Name]RealDB classes where [Name] are all the major features requiring Database access such as 'Fridge', 'Favorites', 'Groceries', 'History', 'Settings'. The StubDB and RealDB classes act mostly as call redirectors to the classes associated with data access specific to one of the SQL tables.

### DomainLayer
This package is where the bulk of the computation is performed. It manages what the user has in their fridge ([Fridge.java](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/SFIS/src/domainLayer/Fridge.java)) and provides a medium ([DBProxy.java](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/SFIS/src/domainLayer/DBProxy.java)) with which clients can access the database functionality. It also manages and manipulates individual food items using the abstraction provided by the StoredItem ([StoredItem.java](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/SFIS/src/domainLayer/StoredItem.java)) class. If you're wondering how this application is managing all of its information, then this [domainLayer](https://github.com/Abdi-F/EECS3311-Group-13/tree/main/SFIS/src/domainLayer) package is what you're looking for.

*Edit (Iteration 2)*: The Fridge class was refactored into the ItemManager class so that other similar logic could extend this new class to follow the Open/Closed Principle. The Fridge class was made to extend ItemManager and some new classes that did the same were GroceryList, Recipe, FavoritesList. Additionally a new set of classes was introduced to support different sorting algorithms using the Strategy Design Pattern.

## Dependencies:
### JUnit 5 (Jupiter)
Wide-variety of testing API calls that aid in both unit and integration testing.
### JDBC 8.0.32
SQL library for Java to implement the persistent storage of the application and ensure retention of user data between sessions.
### MySQL Installation on Local Machine
Requires the setup of the `mysqldump` command. The file path to the bin directory where the mysqldump executable is located must be added to the PATH environment system variable on Windows systems.
### iText7.2.5 (Java PDF Library)
Required jar files: (All of these can be found under the SFIS/lib directory of the project)
- Commons
- IO
- Kernel
- Layout
- Additional Dependencies Required by iText likely for logging purposes:
  - log4j-1.2.16
  - slf4j-api-1.7.9
  - slf4j-log5j12-1.7.9
### Java 9 or newer
To be able to run the .jar application.


## Documentation
All documentation for our application can be found under our document folder found [here](https://github.com/Abdi-F/EECS3311-Group-13/tree/main/documentation) 
### Architecture Design
This documentation visualizes the overall multi-layer architecture that has been used as well as some key Classes and their functionalities. The different versions of this document can be found here in this folder: [Architecture and Class Diagrams (Old and Updated)](https://github.com/Abdi-F/EECS3311-Group-13/tree/main/documentation/Architecture%20and%20Class%20Diagrams%20(Old%20and%20Updated))
### UI Design
This document visualizes the ideal appearance of the application and its UI. It outlines multiple windows which interact with the user in different ways. It is the basis and the end goal of the GUI layer. The UI has been documented across multiple files.
* [Application Main-1.jpg](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Ideal%20UI%20Documentation/Application%20Main-1.jpg): How the user can add from a list of items from the database.
* [Application Main-2.jpg](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Ideal%20UI%20Documentation/Application%20Main-2.jpg): How the user can create their own custom food item.
* [Application Main-3.jpg](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Ideal%20UI%20Documentation/Application%20Main-3.jpg): How the user can edit information about an item they had previously created.
* [Application Main.jpg](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Ideal%20UI%20Documentation/Application%20Main.jpg): The main screen where the user can search for items in their fridge and view a list of their items along with their remaining quantities. 
* [Application UI.png](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Ideal%20UI%20Documentation/Application%20UI.png): The overarching design and usage pattern of the application. Many of these features will be implemented in the later iterations (Iteration 2/3)

UI Designs for Iteration 2 Forwards which are much more concise and simplified can be found here:[Iteration 2 Realistic UI Design](https://github.com/Abdi-F/EECS3311-Group-13/tree/main/documentation/Iteration%202%20Realistic%20UI%20Design)


### Meeting Log
This documentation records meeting discussions, important decisions related to the progress of the project, division of work, or overarching design choices. It also records how developer tasks were specified and both their estimated and actual implementation times. This document can be found here: [Development Log.txt](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Development%20Log.txt) 
### Design Choices Document
This document outlines how the application was built with awareness of the SOLID design principle in mind. It explains for each principle, how it was applied to the design of the application and why the overall application obeys these guidelines. This document can be found here: [Design Choices.md](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Design%20Choices.md).
### Domain-level Class Diagrams
This document visualizes the structure and design of the Classes used to build the applications and how they are interconnected using the UML standard. The focus of this document is on the domain-logic of the application, so the Presentation and Persistence Layers are abstracted. The different versions (old and recent) of this document can be found in this folder: [Architecture and Class Diagrams (Old and Updated)](https://github.com/Abdi-F/EECS3311-Group-13/tree/main/documentation/Architecture%20and%20Class%20Diagrams%20(Old%20and%20Updated)).
### Planning Document 
This documentation holds a breakdown of the application's uses in big user stories and outlines a plan for the Agile Development Process that developers will follow an incremental fashion to release features. It also outlines the purpose, goal and vision of the project in a Vision Statement. The different iterations of this document through each iteration can be be found here: [Planning Documentation (Multi-Iteration)](https://github.com/Abdi-F/EECS3311-Group-13/tree/main/documentation/Planning%20Documentation%20(Multi-Iteration))
### Manual End-to-End Tests
This documentation holds a series of tests for each big user story that defines a set of UI interaction to achieve a certain goal. These tests ensure that the result of user interaction and inputs is valid. Each test has a precise set of steps that must be followed to guarantee the set Expected Results. This documentation can be found here: [EECS 3311 - Manual System Tests.pdf](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Iteration%203%20Documentation/EECS%203311%20-%20Manual%20System%20Tests.pdf)
### Refactoring Report
This document outlines 3 major refactorings that were done in the project to reduce code smells and improve the system design. It mainly targets duplication of code and encompasses reusable features or structures for the rest of the application to use. This documentation can be found here: [Iteration 3 Refactoring Report.pdf](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Iteration%203%20Documentation/Iteration%203%20Refactoring%20Report.pdf)
### Retrospective Activity
This document describes the overall reflections of the group on the system design. Some remaining faults are identified and possible solutions that can be implemented in a Release 2 are identified as well as the criteria for the success of these changes if they were to be performed. The main target points for this activity was looking at the GUI and Database logic design. This document can be found here: [Retrospective Activity.pdf](https://github.com/Abdi-F/EECS3311-Group-13/blob/main/documentation/Iteration%203%20Documentation/Retrospective%20Activity.pdf)

## Production Timeline
The project has been split into 3 releases each of which iterates and improves on the previous release.
### Iteration #01
This release has come out on February 10, 2023. In this release, the user is able to view items in a fridge and add to their fridge either by choosing some food/drink items from a provided list or by defining their own. 
* The codebase is able to support both search, add, remove and view functionality of the big user stories for iteration 1 in the domainLayer.
* The database has been stubbed, so sample data is used instead of real user data and the data does not persist.
* The documentation that has been created in this iteration: UI Design, Architecture Design, Initial Meeting Log, Design Choices Document, Class Diagrams.
* An initial executable has been released.
### Iteration #02
This release has come out on March 10, 2023. This release covers some GUI functionality leftover from Iteration 1, 4 key new features, application adjustments requested by clients, and test/database development.
* The program now supports the GUI functionality to remove items from the fridge, and view their items in a more spacious layout called 'Expressive View'.
* 4 Key New Features: sorting of Fridge items, assigning of Expiry Dates, setting 'Favorited Items', generating/printing a Grocery List.
* Client Requested Adjustments: 
** Item Increment Bugfix
** Clearing input from fields on form submission
** Prevent multiple windows Quality of Life Change
** [New User Story] Let user freely browse through database catalogue items without needing to search
* Unit-testing for domain level classes and integration testing to integrate the Database securely into the system.
* Implementing actual database access logic with MySQL and appropriate login functionality to access the database as a user.
** Extended the Database to support storage of 'Favorites List' and addition of Expiry Dates
### Iteration #03
This release has come out on April 7. 2023. It covers entirely new advanced functionality to increase user convenience. 5 main features were supported by this  iteration and bugs reported by the QA team were all addressed and resolved. Additionally, 3 major refactoring (and other minor ones) were undergone during this iteration to better the overall system design and reduce technical debt.
* 5 Main Features: Setting User Preferences, Tracking and Viewing Consumption History, Export/Import Data (mainly for Backing up data), Recipe Recommendations, Smart Feature for Automatic Stock Adjustments.
* User Input Cleanups to prevent misuse of system and/or bugs due to unexpected input from the user end.
* Applying heavy refactoring to the Database and GUI to reduce duplicate code, increase modularity, maintainability and reduce some unnecessary coupling.
* Designing manual end-to-end consumer tests that can be performed algorithmically by users following precise instructions.

