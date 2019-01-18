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
+ `/user/:userId`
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
+ `/review/:reviewId`
  + `ReviewComponent`
+ `/shows`
  + `ShowsIndex`
    + `ShowsIndexItem`
    + `ShowsIndexItemComponent`
+ `/show/:showId`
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
+ `/list/:listId`
  + `ListComponent`
  + `ShowIndex`
    + `ShowIndexItem`
  + `AddShowForm`