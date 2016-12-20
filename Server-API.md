## parseSchema(schema: String)

This method takes in your graphQL schema as an input. This has to be the **first** function to be called when setting up subQL. This method call allows subQL to understand what the schema looks like before it tries to register the types and resolvers described in the schema. 

## registerResolver(...rootFn: Function)

Registers a resolver function with subql. All resolver functions need to be registered with subQL. This is necesary so getRoot will return all the functions described in the graphQL schema. If any resolvers are missing, getRoot will not return the full set of resolvers described in the graphQL schema. 

Resolver functions must be named functions (ie. anonymous functions will not work). The function's name will be used as the key to that function in the root object returned by **getRoot()**.

## getRoot()

Returns the root object for use with graphQL. All methods registered with subQL will be returned as an object with the names of the functions as the keys and the functions as the values.

## registerType(classType: Function, ...uniqKeys: String)

Registers the class type that corresponds with the types described in the graphQL schema. This method takes in the class function as the first parameter and a list of strings that represents the attributes(keys) to that class that is constant and unique to each instance of that class. subQL uses these keys to generate unique identifiers for the data passing through graphQL in order to determine what data is being subscribed to and when a mutation should trigger an update to the clients subscribed to that data. All types must be registered with subQL.

For example, if we are working with a schema that has a Post type. This Post type might contain the following attributes: id, author, content, datecreated, dateedited, likes, comments. The constant and unique parts of a Post type would be the **id**, **datecreated**, and possibly the **author**. These keys are the right choice because through the lifetime of an instance of this post object, the id, author, and datecreated attributes will not change. With a specific instance of a Post object, no other instance of a Post object will share the same id, author, and datecreated values. This is how registerType should be invoked:

```
    class Post{
      constructor(id, author, content, datecreated, dateedited, likes, comments){ ... }
    }
    registerType(Post, id, author, datecreated);
```

## triggerType(typename: String, result: Object)

This method is used for triggering an update to clients subscribing to the data contained in result. triggerType requires a typename as the first parameter. The typename specifies the name of the type that is contained in result. The second parameter is the object used to trigger the update to subscribers. 

For example, the graphQL schema defines a ```user``` resolver function. Another resolver function may be a ```post``` method that adds a post to a certain user's photo feed. As a side effect to the post function, the user model is updated with the new number of photos that user has on their photo feed. subQL would typically be unable to detect the change to the user object because it detects a change to the post/[post] result. triggerType would be used in this senario to trigger an update to the clients subscribed to the user object by invoking ```triggerType``` and passing in the updated User object.