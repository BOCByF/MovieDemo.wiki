## Search view:

### SV-001: Search with empty message
Given user opens app

When user does not enter any search query

Then app should show message "Start by enter a movie name in the search bar"

### SV-002: Search with list of movies
Given user opens app

When user enter search query "Jo"

Then app show a list of movies with "Jo" in the name

### SV-003: Search pagination
Given user opens app

And user enter search query "Jo"

And app show a list of movies with "Jo" in the name

When user keep on scroll down

Then app shows more movies

### SV-004: Add favourite movie
Given user opens app

And user search with a query

And user select a movie for details

And user click on favourite button

When user click on back button

Then app shows the movie with favourite button

### SV-005: Remove favourite movie
Given user opens app

And user search with a query

And user select a movie for details

And user click on favourite button

And user select favourite tab

And user select a favourite movie

And app show movie details with favourite button light up

And user click on favourite button

And favourite button should light off

When user select search tab

Then the movie item should not show favourite icon

### SV-006: Offline mode enabled
Given user opens app

When user select settings tab

And user switch on offline settings item

And user select search tab

Then app shows search results with existing search terms

And app cannot show new data via pagination

And app cannot search on any new term

## Favourites view:

### FV-001: Add favourite movie
Given user opens app

And user search with a query

And user select a movie for details

When user select favourite button

Then favourite button should light up

### FV-002: Show favourite movie
Given user opens app

And user search with a query

And user select a movie for details

And user select favourite button

When user select favourite tab

Then the app show the favourite movie

### FV-003: Show favourite movie details
Given user opens app

And user search with a query

And user select a movie for details

And user select favourite button

And user select favourite tab

When user select a favourite movie

Then app show movie details with favourite button light up

### FV-004: Remove a favourite movie
Given user opens app

And user search with a query

And user select a movie for details

And user select favourite button

And user select favourite tab

And user select a favourite movie

And app show movie details with favourite button light up

When user click on favourite button

Then favourite button should light off

### FV-005: Favourite movie removed from favourite list
Given user opens app

And user search with a query

And user select a movie for details

And user select favourite button

And user select favourite tab

And user select a favourite movie

And app show movie details with favourite button light up

And user click on favourite button

And favourite button should light off

When user click on back button

Then the favourite movie item should disappear in favourite tab

## Settings view:

### STV-001: Enable offline mode

Given user opens app

When user clicks on settings tab

And user switch on offline settings item

Then app shows Offline mode item on navigation bar

And app shows Offline message under offline settings item

And app shows Offline alter on top of the screen


