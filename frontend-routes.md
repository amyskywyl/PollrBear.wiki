## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/my/polls`
  + `PollIndex`
    + `PollIndexItem`
+ `/:userId`
  + `ProfileComponent`
  + `PollIndex`
    + `PollIndexItem`
+ `/my/polls/new`
  + `PollForm`
+ `/my/polls/pollType/:pollId`
  + `PollShow`
+ `/my/polls/pollType/:pollId/edit`
  + `PollForm`