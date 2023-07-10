Welcome to the MovieDemo wiki!

This demo presents a fusion version of BLoc + MVVM architecture with local cache via CoreData.
It contains the following **Views/UI-related features**:
1. Search a movie and list results
2. Show movie details 
3. Mark a movie as favourite and list all favourites
4. Toggle offline mode to use only cached data

**None UI related features include:**

- Table view pagination
- CoreData
- Universal error handling

**Architecture of the app** 

The app is generally divided into 3 components with limited responsibilities:
1. UI layer: Including view controller and view. Together, they are responsible to receive and pass-on signals (e.g. App notifications; user interactions) to other logic controlling objects.
2. Business logic layer: Including Business logic controller and view model. 
 - Business logic controller Handles signals from UIlayer according to business logic, typically triggers remote data calls and view updates; 
 - View model translates data model objects(passed in from business logic cotroller) to data that the view can directly consume, eliminating any complex logic from the view itself.
3. Task workers: Including a varity of objects that serves particular tasks. Examples are:

 - Data provider components: Abstracts data access and aggregats data from different sources
 - Dependency Injection components: Separate object instantiation from use of objects and consolidate object dependency management.
 - Universal error handling components: Handle app error via an unified interface.

**Future improvements:**

- Feature: App-wide signal framework
- Feature: Universal link
- Feature: push notification
- Feature: feature toggle

- UI Feature: Onboarding flow 
- UI Feature: Loading placeholder state
- UI Feature: Search suggestions