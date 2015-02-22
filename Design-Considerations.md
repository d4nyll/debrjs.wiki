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
1. A new object per revision, contains all properties with version id. Pros - Easy and quick to implement. Cons - inefficient when querying since all questions must be sorted to obtain the latest version before querying.
2. A new object per revision, with version id and a current flag. Pros - (Compared to 1.) Pros - More efficient when querying. Cons - Must update the current flag - cannot guarantee transaction.
3. Stores only the difference between revisions. Pros - Save space. Cons - must rebuild the document each time it is queried - complex (aggregation framework or MapReduce) and slow.

#### How to store?
1. All revisions inside a single document. Pros - Ensures atomicity. Cons - Large files makes querying slow; each file has a size limit
2. One document per revision. Cons - Takes a lot of space

#### Improvements
1. Archive old revisions into a separate collection

#### Final Decision
1. One document per revision - potential for hundreads of revisions
2. A new object per revision with version ID and a `current` flag
3. Use Cron-like operations to archive document which are older than 5 revisions
4. Have Cron-like operations which checks for documents with the same question ID, different revisions but have the `current` flag, which can occur when the writing operation succeeded but the update operation didn't. Also sort the results to ensure it *is* indeed the latest revision.

#### Future considerations
1. Stores only the difference between revisions in the Archive collection as it saves space and it will not be accessed frequently so can be slow.

### ID value
While it is easy to use an [ObjectID](http://docs.mongodb.org/manual/reference/object-id/) value for the question and answers, it is not very human-readable/friendly. Thus, it would be much more intuitive to a user if the question and answers are identified using a sequential sequence of numbers. To implement this, we will use the [Counters Collection pattern](http://docs.mongodb.org/manual/tutorial/create-an-auto-incrementing-field/#use-counters-collection).