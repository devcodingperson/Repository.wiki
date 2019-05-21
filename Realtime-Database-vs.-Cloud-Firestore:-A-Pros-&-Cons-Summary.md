## Realtime Database vs. Cloud Firestore: A Pros & Cons Summary

Rather than act as a replacement for the other, Realtime Database and Cloud Firestore provide options so developers can choose the database that suits their needs and still leverage the large ecosystem of other Google and Firebase services in their own systems.

### Why Choose Realtime Database
* You want a system that can easily track multiple live “streams” of data in realtime. Examples include live chat, location based events, realtime games or collaboration.
* You expect to be making a lot of small writes/reads to the database.
* You're fine with handling JSON data objects, while validating type yourself.
* You do not foresee any need for complex queries on your dataset.
* You're ready to manage a flat and heavily denormalized database.

### Why Choose Cloud Firestore
* You want to build an app that offers a lot more than the real-time features. You can always leverage both backends together if you need to incorporate an important real-time feature.
* You want a more traditional data schema, but desire to retain the ability of realtime listeners as well as the multitude of other Firebase platform features.
* You expect to make few but large CRUD operations.
* You want to be able to query data on multiple fields.