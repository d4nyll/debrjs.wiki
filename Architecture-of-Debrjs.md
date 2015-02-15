Debrjs is built with [Meteor](https://www.meteor.com/), "a complete open source platform for building web and mobile apps in pure JavaScript."

Debrjs uses [MongoDB](http://www.mongodb.org/) as its database.

### Collections
Debrjs is simple and relies on only two collections:

* `users` - stores all user data such as username, preferences, favourites etc. - managed by the `accounts` Meteor package
* `questions` - stores all questions, their votes, and answers with their version range

Answers will be versioned.