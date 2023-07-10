### App architecture diagram:

![MovieDemo drawio](https://github.com/BOCByF/MovieDemo/assets/2275633/87a3306e-b858-4a4a-ae1d-efa3d335c508)

### App architecture design considerations:

**- Multiple data source aggrigation:**
> App offers offline mode thus it's essential to handle data from multiple sources, in particular, data from core data and data from network calls need to be aggrigated into 1 complete data graph. As a result, the data layer(DataProvider) contains a interface and it's implementation, with dependency is managed by DependencyInjection component. In the data provider implementation, the app can choose to register multiple data sources, be it core data, remote network call or even mock data, all the data from different sources and potentially different formats are converted to unified data model and managed in the data provider sigelton via dependency injection.

- Separation of CoreData model to App's data model
> It is a delibrate choice that CoreData model is separated to the app's data models. This is because CoreData is essentially a data persistent framework and by nature is slow. If we simply use CoreData model everywhere in the business logic and UI logic, there will be mainly 3 problems: 1. App UI is slow 2. Random data access crashes when accessing / deleting data 3. App is heavily depend on an external framework. 
> In fact, although it is atttempting to use a "unified" form of data through out the app for 2 reasons: firstly, multiple data will need multiple ways to convert data to other forms; secondly, most data are essentially the same thing and duplicate code is no good. However, at least in the scenarios of this app, it could turn out to be a lazyness of the developer. Now, if we agree that the data model is the core of the app then it's also the core of every component of the app. If we have 1 unified data model in a multi-component app, that means multiple components will be dependent on this data model. As you can probably see here, this can cause multiple violation to the SOLID principles. The data model will have multiple reason to change and further, it will contain extra data when it's used in any one component. 
> In contrast, if view has its own ViewModel, remote data has data model and CoreData has core data model, the flow of data would be clear and any issues observed in the app could be easily addressed by identifing related data types.
