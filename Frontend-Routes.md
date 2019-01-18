## Frontend Routes
Our components are organized like so:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/` 
  + `Splash`
+ `/sign-in`
  + `SessionForm`
+ `/create-account`
  + `CreateAccountForm`
+ `/users/:userId`
  + `ProfileComponent`
  + `ProfileReviewsIndex`
    + `ProfileReviewsIndexItem`
  + `ProfileListsIndex`
    + `ProfileListsIndexItem`
  + `WatchStatusComponent`
+ `/activity`
  + `ReviewIndex`
    + `ReviewIndexItem`
    + `ReviewIndexItemComponent`
+ `/reviews/:reviewId`
  + `ReviewComponent`
+ `/shows`
  + `ShowsIndex`
    + `ShowsIndexItem`
    + `ShowsIndexItemComponent`
+ `/shows/:showId`
  + `ShowComponent`
  + `ReviewIndex`
    + `ReviewIndexItem`
  + `AddReviewForm`
  + `ListIndex`
    + `ListIndexItem`
  + `AddListForm`
+ `/lists`
  + `ListIndex`
    + `ListIndexItem`
    + `ListIndexItemComponent`
+ `/lists/:listId`
  + `ListComponent`
  + `ShowIndex`
    + `ShowIndexItem`
  + `AddShowForm`