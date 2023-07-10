## Search view:

### SV-001:

### SV-004:
Given user opens app

And user search with a query

And user select a movie for details

When user select favourite button

Then favourite button should light up

## Favourites view:

### FV-001:
Given user opens app

And user search with a query

And user select a movie for details

When user select favourite button

Then favourite button should light up

### FV-002:
Given user opens app

And user search with a query

And user select a movie for details

And user select favourite button

When user select favourite tab

Then the app show the favourite movie

### FV-003:
Given user opens app

And user search with a query

And user select a movie for details

And user select favourite button

And user select favourite tab

When user select a favourite movie

Then app show movie details with favourite button light up

### FV-004:
Given user opens app

And user search with a query

And user select a movie for details

And user select favourite button

And user select favourite tab

And user select a favourite movie

And app show movie details with favourite button light up

When user click on favourite button

Then favourite button should light off

### FV-005:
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

### FV-006:
Given user opens app

And user search with a query

And user select a movie for details

And user select favourite button

And user select favourite tab

And user select a favourite movie

And app show movie details with favourite button light up

And user click on favourite button

And favourite button should light off

When user select search tab

Then the movie item should not show favourite icon

## Settings view:

### STV-001:

Given user opens app

When user clicks on settings tab

And user switch on offline settings item

Then app shows Offline mode item on navigation bar

And app shows Offline message under offline settings item

And app shows Offline alter on top of the screen

### STV-002:

Given user opens app

When user select settings tab

And user switch on offline settings item

And user select search tab

Then app shows search results with existing search terms

And app cannot show new data via pagination

And app cannot search on any new term


