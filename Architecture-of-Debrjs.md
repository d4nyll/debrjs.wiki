## Platform
Debrjs is built with [Meteor](https://www.meteor.com/), "a complete open source platform for building web and mobile apps in pure JavaScript."

## Database
Debrjs uses [MongoDB](http://www.mongodb.org/) as its database.

### Collections
Debrjs is simple and relies on only three collections:

* `users` - stores all user data such as username, preferences, favourites etc. - managed by the [`accounts`](http://docs.meteor.com/#/full/accounts_api) Meteor package
* `questions` - stores all questions, their votes, and aliases
* `answers` - stores all answers, their votes, and answers with their version range

Answers will be versioned as described on the [Design Considerations](https://github.com/d4nyll/debrjs/wiki/Design-Considerations#versioning) page.

We will use the [`meteor-simple-schema`](https://github.com/aldeed/meteor-simple-schema), [`meteor-collection2`](https://github.com/aldeed/meteor-collection2) to apply a schema to all collections. [`meteor-autoform`](https://github.com/aldeed/meteor-autoform) will be used to generate the UI for updating the collections.

## UI Components
### Diffs
[jsdiff](https://github.com/kpdecker/jsdiff) will be used to highlight differences between revisions.