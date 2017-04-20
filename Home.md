# FileBaser
Hey, be welcome to FileBaser. Before we can start I need to explain you what am I.
FileBaser is a simple and minimal DBEngine build to work on OS files. I strongly recommend you to use it only in minimal applications and fast development. Even I'm a great tool for saving data, I'm still too much behind on security, performance and technological information from other business databases.

Now that everything about me is explained, let's start.

## Table of Contents
* [Querying](#querying)

## Querying
As you already now, I can be powerful querying data, so, let's start.
```javascript
    let collection = db.getCollection('users');

    let users = collection.find({
        limit: 10,
        offset: 20,
        where: {
            name: {'like': 'mike'},
            active: {'eq': true}
        }
    });
```