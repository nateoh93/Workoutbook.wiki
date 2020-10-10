## Frontend Routes
+ `Root`
  + `App`
    + `NavBar` - Displayed if user is logged in.
    + `Modal` - Used for login / signup and post forms.
    + (Main Components)

### Main Components

+ `/` - Displays login and signup. User will be directed here if not logged in.
  + `Splash`
  + `LoginForm`
  + `SignupForm`
+ `/feed` - User will be directed here if logged in or attempts to visit splash page. Newsfeed will display posts / comments, additional information on the right and left side of the newsfeed
  + `PostForm`
  + `PostFeedIndex`
    + `PostIndexItem`
      + `CommentIndex`
        + `CommentIndexItem`
        + `CommentForm`
+ `/users/:userId` - Displays profile page with user information, friends, and posts / comments.
  + `ProfileHeader`
    + `CoverPhoto`
    + `ProfilePhoto`
    + `FriendRequestForm`
    + `ProfileNavBar`
  + `ProfileInfo`
  + `FriendIndex`
    + `FriendIndexItem`
  + `PostForm`
  + `PostIndex`
    + `PostIndexItem`
      + `CommentIndex`
        + `CommentIndexItem`
        + `CommentForm`