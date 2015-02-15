This page details the design considerations for the different components of Debrjs.

## Platform
[Meteor](https://www.meteor.com/) was chosen as the underlying platform for Debrjs because:
1. Open-source
2. Rapid prototyping - a prototype can be made at lightening speed
3. Easy to learn - one language on both client and server Javascript - exposes to many contributor
4. Great community
5. Mobile support - write once, use for many
6. Potential - real-time synchronized multi-user editing, 

## Database
[MongoDB](http://www.mongodb.org/) was chosen as the database for Debrjs because:
1. The data storage platform most supported by Meteor.
2. The JSON (and BSON) object structure fits well with our data-types - questions are real-life objects that have answer, users have questions, preferences etc.

### Versioning
Versioning was not as simple as first thought, because the chosen method must be able to deal with:

1. Conflicting edits

#### What to store?
1. A new document per revision, with version id. Pros - Easy and quick to implement. Cons - Takes a lot of space, inefficient when querying since all questions must be sorted to obtain the latest version before querying.
2. A new document per revision, with version id and a current flag. Pros - (Compared to 1.) Pros - More efficient when querying. Cons - Must update the current flag - cannot guarantee transaction.
3. Stores only the difference between revisions. Pros - Save space. Cons - must rebuild the document each time it is queried.

#### How to store?
1. All revisions inside a single document. Pros - Ensures atomicity. Cons - Large files makes querying slow; each file has a size limit
2. One document per revision

#### Improvements
1. Archive old revisions into a separate collection