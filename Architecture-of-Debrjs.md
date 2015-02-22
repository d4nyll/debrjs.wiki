## Platform
Debrjs is built with [Meteor](https://www.meteor.com/), "a complete open source platform for building web and mobile apps in pure JavaScript."

## Database
Debrjs uses [MongoDB](http://www.mongodb.org/) as its database.

### Collections

#### Core

Debrjs is simple and the core functions relies on only five collections:

* `users` - stores all user data such as username, preferences, bookmarks etc. - managed by the [`accounts`](http://docs.meteor.com/#/full/accounts_api) Meteor package
* `versions` - stores all the versions of the software, must be according to [Semantic Versioning 2.0.0](http://semver.org/)
* `questions` - stores all questions, their votes, and aliases
* `answers` - stores all answers, their votes, and answers with their version range
* `counters` - stores the latest sequence of IDs for the answers and questions collection

Answers will be versioned as described on the [Design Considerations](https://github.com/d4nyll/debrjs/wiki/Design-Considerations#versioning) page.

We will use the [`meteor-simple-schema`](https://github.com/aldeed/meteor-simple-schema), [`meteor-collection2`](https://github.com/aldeed/meteor-collection2) to apply a schema to all collections. [`meteor-autoform`](https://github.com/aldeed/meteor-autoform) will be used to generate the UI for updating the collections.

#### Additional features

To make Debrjs a more full-featured platform, we added a chat and mail feature, and so the database contains these additional collections:

* `mail` - stores all direct (private) mail from one user to another
* `channels` - stores all the names of the channels used in chat
* `messages` - stores all the messages from chat

These additional features, once mature, will likely migrate to its own package.

## Security

All changes to collections must be done through server-side methods, which will:

1. Check whether the user has permissions to perform the action, using the [`meteor-roles`](https://github.com/alanning/meteor-roles) package, and
2. Check whether the new document fits the schema using the `meteor-collection2` package

The following will be published to the user, and subscribed at the template-level:

1. All properties of the `user` document for the current user for the user page
2. The answer and question document for the current page
3. The latest, say, 20 questions for the front page

## UI Components
### Diffs
[jsdiff](https://github.com/kpdecker/jsdiff) will be used to highlight differences between revisions.